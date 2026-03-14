# Space Planning Helper

A custom app for working with Blue Yonder (JDA/Intactix) Space Planning data — planograms, fixtures, products, and positions.

## Blue Yonder Space Planning Schema Reference

### File Formats
- **PSA files** (`.psa`) — Microsoft Jet Database Engine files (renamed Access databases)
- **JDA files** (`.jda`) — Newer flat-file format used by Blue Yonder Space Planning
- PSA files can be opened via Jet/OLEDB drivers or imported as CSV via tools like Alteryx

### Object Hierarchy

```
Configuration (application-level)
  └── Project (units, default merch attributes, product ID type)
        ├── Product (dimensions, packaging, category segments, KPIs — shared across planograms)
        ├── Planogram (name, traffic flow, total space, time period)
        │     ├── Performance (product × planogram — KPIs like Unit Movement)
        │     ├── Segment (subdivisions, e.g. gondola sections)
        │     │     └── Fixture (shelves, pegboards, bins, rods, signs)
        │     │           ├── Position (product placement — orientation, # of facings)
        │     │           ├── Divider (separators between positions)
        │     │           └── Peg (peghole count, dimensions, price tag location)
        │     └── Drawing (visual aids, not physical)
```

### Automation API (.NET)

```
Namespace: JDA.Intactix.Automation.Space

Objects:
  Space.Project
  Space.Planogram
  Space.Segment
  Space.Fixture          → SpaceFixtureFields enum
  Space.Product          → SpaceProductFields enum
  Space.Position         → SpacePositionFields enum

Key methods:
  SpacePlanning.OpenProjectFile()
  SpacePlanning.OpenProjectFromDatabase()
  SpacePlanning.SelectSegment()
  SpacePlanning.SelectFixture()
  SpacePlanning.FindProduct()
  SpacePlanning.DeletePosition()
  SpacePlanning.SaveAsPlanogramVersionToDatabase()
```

### User-Definable Fields Per Object
- 50 Description fields
- 50 Number fields
- 20 True/False fields
- 4 Option selection fields
- 12 Combo selection fields
- ~2,000+ total field types across all objects

### Standard Product Fields

| Field | Description |
|-------|-------------|
| UPC / ID | Unique product identifier |
| Height, Width, Depth | Product dimensions |
| Weight | Product weight |
| Package Style | Can, bottle, box, etc. |
| Category / Subcategory | Segmentation |
| Brand | Manufacturer |
| Description | Product name |
| Unit Movement | Sales velocity |
| Facings | Number of front-facing units |
| Case Pack | Units per case |
| Case UPC | Shipping container code |
| Case H/W/D | Case dimensions |

## Sample Data (Beer Planogram)

The `data/` directory contains a complete sample beer planogram dataset with realistic dimensions:

| File | Records | Description |
|------|---------|-------------|
| `beer_products.csv` | 35 | Product master data — UPC, dimensions, pricing, case pack |
| `beer_fixtures.csv` | 15 | Shelf fixtures across 3 segments (5 shelves each) |
| `beer_positions.csv` | 35 | Product placements with facings and orientation |
| `beer_planogram.csv` | 1 | Planogram header — "Beer Cooler Door - Convenience" |
| `beer_segments.csv` | 3 | Domestic/Light, Import/Craft, Singles/Seltzer/NA |
| `beer_performance.csv` | 35 | Sales, profit, days of supply, contribution % |

Brands included: Budweiser, Bud Light, Coors Light, Miller Lite, Michelob Ultra, Corona Extra, Modelo Especial, Heineken, Samuel Adams, Sierra Nevada, Blue Moon, Lagunitas, White Claw, Truly, Athletic Brewing, Heineken 0.0

Full schema documentation: [`schema/blue_yonder_schema.md`](schema/blue_yonder_schema.md)

## Data Sources

- [UPC Data Market](https://www.upcdatamarket.com/) — 150,000+ beverage records with UPC, dimensions, case pack (paid)
- [Plotly beers.csv](https://github.com/plotly/datasets/blob/master/beers.csv) — Free craft beer dataset (no dimensions)
- [Craft Beers Dataset](https://github.com/nickhould/craft-beers-dataset) — Free brewery/beer data

## References

- [Space Planning Object Hierarchy — Cantactix](https://cantactix.com/objecthierarchy/)
- [JDA Automation Scripts — GitHub](https://github.com/iyngr/JDA-Automation)
- [Blue Yonder Support — Sample SA Pro Scripts](https://support.jda.com/s/article/Where-can-I-find-sample-Space-automation-or-Space-Automation-Professional-scripts)
