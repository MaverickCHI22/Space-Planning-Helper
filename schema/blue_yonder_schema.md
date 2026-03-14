# Blue Yonder (JDA/Intactix) Space Planning — Complete Schema Reference

## File Formats

### PSA Files (.psa)
- **Format:** Microsoft Jet Database Engine (renamed .mdb files)
- **Can be read with:** OLEDB/ODBC drivers, Python `access-parser` or `mdb-parser`, Alteryx (as CSV), or renamed to .mdb and opened in MS Access
- **Contains:** Everything within a single Project object
- **Total fields:** ~2,000+ across all objects

### JDA Files (.jda)
- **Format:** Newer flat-file format used by Blue Yonder Space Planning
- **Can be read with:** Alteryx (input as CSV), or converted to XML for parsing

### PEM (Planogram Exchange Management)
- XML-based import/export format for CKB (Category Knowledge Base)
- Used for exchanging planograms between systems

---

## Object Hierarchy

```
Configuration (application-level settings)
  └── Project
        │   - Default merchandising attributes
        │   - Product ID type (UPC vs ID)
        │   - Unit system (inches vs centimeters)
        │
        ├── Product (shared across all planograms in project)
        │     - Dimensions (H/W/D), weight
        │     - Packaging style
        │     - Category segmentation
        │     - KPIs
        │     - Brand, description, UPC
        │
        └── Planogram
              │   - Name, traffic flow direction
              │   - Total space required
              │   - Time period / life cycle dates
              │
              ├── Performance (Product × Planogram)
              │     - Unit Movement
              │     - Sales, profit
              │     - Planogram-specific KPIs
              │
              ├── Segment (gondola sections)
              │     └── Fixture (shelves, pegboards, bins, rods, signs)
              │           │   - Physical dimensions
              │           │   - Fixture type
              │           │   - Merchandising rules
              │           │
              │           ├── Position (product placement)
              │           │     - Orientation
              │           │     - Number of facings (H/W/D)
              │           │     - X/Y coordinates
              │           │
              │           ├── Divider (position separators)
              │           │
              │           └── Peg (for pegboard fixtures)
              │                 - Peghole count
              │                 - Dimensions
              │                 - Price tag location
              │
              └── Drawing (visual aids, not physical)
```

---

## Automation API (.NET)

### Namespace
```
JDA.Intactix.Automation
JDA.Intactix.Automation.Space
```

### Core Objects
| Object | Enum | Description |
|--------|------|-------------|
| `Space.Project` | — | Top-level container |
| `Space.Planogram` | `SpacePlanogramFields` | Individual planogram |
| `Space.Segment` | — | Gondola section |
| `Space.Fixture` | `SpaceFixtureFields` | Shelf/pegboard/bin |
| `Space.Product` | `SpaceProductFields` | Product master data |
| `Space.Position` | `SpacePositionFields` | Product placement |

### Key Methods
```vb
SpacePlanning.OpenProjectFile(path)
SpacePlanning.OpenProjectFromDatabase(dbKey)
SpacePlanning.SelectDatabase()
SpacePlanning.SetActivePlanogram(planogram)
SpacePlanning.SelectSegment(segment)
SpacePlanning.SelectFixture(fixture)
SpacePlanning.FindProduct(product)
SpacePlanning.DeletePosition(position)
SpacePlanning.DeselectAllObjects()
SpacePlanning.SaveAsPlanogramVersionToDatabase()
```

### SA Pro API Features (2018.1+)
- `WhereConditions` — filter parent/child objects
- `SetMultipleFieldValues` — batch update fields (expanded beyond Performance)
- .NET Framework 4.7.1, Visual Studio 2017
- Web-based CKB connections

### Help Documentation
Located at: `C:\Program Files (x86)\Common Files\JDA\prospaut.chm`

---

## User-Definable Fields (Per Object)

Each object type (Product, Fixture, Position, Segment, Planogram) supports:

| Field Type | Count |
|-----------|-------|
| Description (text) | 50 |
| Number | 50 |
| True/False (boolean) | 20 |
| Option selection | 4 |
| Combo selection | 12 |

---

## Standard Product Fields

| Field | Type | Description |
|-------|------|-------------|
| UPC | Text | Universal Product Code (unique identifier) |
| ID | Text | Internal product ID (alternative to UPC) |
| Description | Text | Product name/description |
| Brand | Text | Manufacturer/brand name |
| Height | Decimal | Product height (inches or cm) |
| Width | Decimal | Product width |
| Depth | Decimal | Product depth |
| Weight | Decimal | Product weight |
| Package Style | Text | Can, bottle, box, etc. |
| Category | Text | Top-level classification |
| Sub-Category | Text | Secondary classification |
| Segment | Text | Tertiary classification |
| Sub-Segment | Text | Fourth-level classification |
| Unit Movement | Decimal | Sales velocity |
| Case Pack | Integer | Units per shipping case |
| Case UPC | Text | Shipping container UPC |
| Case Height | Decimal | Case dimensions |
| Case Width | Decimal | Case dimensions |
| Case Depth | Decimal | Case dimensions |

## Standard Position Fields

| Field | Type | Description |
|-------|------|-------------|
| Product (UPC/ID) | Text | Link to product |
| Facings Wide | Integer | Horizontal facings |
| Facings High | Integer | Vertical stacking |
| Facings Deep | Integer | Depth stacking |
| Orientation | Text | Front, left, right, top, back, bottom |
| X Position | Decimal | Horizontal offset on fixture |
| Y Position | Decimal | Vertical offset on fixture |
| Caps | Integer | Cap count (stackable items) |

## Standard Fixture Fields

| Field | Type | Description |
|-------|------|-------------|
| Name | Text | Fixture identifier |
| Type | Text | Shelf, Pegboard, Bin, Rod, Sign |
| Width | Decimal | Fixture width |
| Height | Decimal | Fixture height |
| Depth | Decimal | Fixture depth |
| Y Position | Decimal | Height from floor |
| Notch Number | Integer | Notch/slot position |
| Thickness | Decimal | Shelf thickness |
| Overhang | Decimal | Front overhang |
| Slope | Decimal | Shelf angle |

## Standard Planogram Fields

| Field | Type | Description |
|-------|------|-------------|
| Name | Text | Planogram name |
| Traffic Flow | Text | Left-to-right or right-to-left |
| Total Linear | Decimal | Total linear space |
| Total Square | Decimal | Total square footage |
| Total Cubic | Decimal | Total cubic footage |
| Number of Segments | Integer | Segment count |
| Life Cycle Start | Date | Effective start |
| Life Cycle End | Date | Effective end |

## Performance Fields (Product × Planogram)

| Field | Type | Description |
|-------|------|-------------|
| Unit Movement | Decimal | Units sold per time period |
| Sales | Decimal | Dollar sales |
| Profit | Decimal | Profit |
| Days of Supply | Decimal | Inventory metric |
| POSSALES (Value1) | Decimal | POS sales data |
| POSQTY (Value2) | Decimal | POS quantity data |

---

## Compatible Export Formats

| Software | Format | Notes |
|----------|--------|-------|
| Blue Yonder | .psa, .jda | Native formats |
| GoPlanogram | .psa import, XLSX/CSV export | [Docs](https://goplanogram.com/documentation/admin/uploadingProducts.html) |
| EZPOG | .psa export, Excel import | UPC-based matching |
| DotActiv | .psa ↔ .flp conversion | Field mapping UI |
| Quant Retail | CSV import/export | EAN/ProductID + ShelfIndex |
| Nexgen POG | .psa, XML, Excel import | |
| Shelf Logic | .psa compatible | |

---

## GoPlanogram CSV/XLSX Import Schema (Cross-Reference)

### Required
| Column | Type | Max Length |
|--------|------|-----------|
| ProductID | Text | 50 chars (must be first column) |
| CatalogName | Text | 150 chars |
| Height | Decimal | inches or cm |
| Width | Decimal | inches or cm |

### Recommended
| Column | Type | Notes |
|--------|------|-------|
| Depth | Decimal | inches or cm |
| CatalogCategory | Text | 150 chars |
| PictureFilename | Text | 150 chars |

### Optional
| Column | Type | Notes |
|--------|------|-------|
| CatalogSubCategory | Text | Requires CatalogCategory |
| CatalogSubsubcategory | Text | Requires SubCategory |
| ShortDescription | Text | 150 chars |
| UPC | Text | 50 chars |
| Price | Decimal | Retail price |
| Cost | Decimal | Item cost |
| BestSelling | Decimal | Sales velocity |
| PegholeDown | Decimal | Distance from top (default 0.5") |
| PegholeRight | Decimal | Distance from left (default center) |
| Peghole2Down | Decimal | Second peghole from top |
| Peghole2Right | Decimal | Second peghole from left |
| HookID | Char | J (default), S, or L |
| Hidden | Char | F (visible) or T (hidden) |
| Color | Text | CSS/hex/RGB |
| Type | Char | S=standard, BI, Sign, HS, CF, FPL, P, U |
| #CustomField | Text | Prefix with # for custom fields (up to 15) |

---

## Python Tools for Reading PSA Files

```python
# Option 1: access-parser (pure Python, cross-platform)
from access_parser import AccessParser
db = AccessParser("planogram.psa")
print(db.catalog)  # list all tables
data = db.parse_table("table_name")

# Option 2: mdb-parser (requires mdb-tools)
from mdb_parser import MDBParser
db = MDBParser(file_path="planogram.psa")
print(db.tables)
table = db.get_table("table_name")

# Option 3: pyodbc (Windows with ACE driver)
import pyodbc
conn = pyodbc.connect(
    r"Driver={Microsoft Access Driver (*.mdb, *.accdb)};"
    r"DBQ=planogram.psa;"
)
cursor = conn.cursor()
for table in cursor.tables():
    print(table.table_name)
```
