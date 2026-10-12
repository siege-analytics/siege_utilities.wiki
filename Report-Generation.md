# Report Generation

The reporting package produces PDFs, PowerPoint decks, charts, hex cartograms, and 3D maps. All output supports client branding.

## Installation

```bash
pip install "siege-utilities[reporting]"
```

This installs matplotlib, seaborn, folium, plotly, reportlab, python-pptx, and pillow.

For 3D maps, also install:

```bash
pip install "siege-utilities[3d]"
```

## PDF Reports

```python
from siege_utilities.reporting import ReportGenerator

generator = ReportGenerator()
# Configure and generate PDF reports
```

The report generator uses ReportLab for PDF creation. It supports:

- Title pages with branding
- Table of contents (auto-generated from report structure)
- Content pages with charts, tables, and narrative text
- Professional page templates

### Page Templates

```python
from siege_utilities.reporting import (
    create_title_page,
    create_table_of_contents,
    create_content_page,
    generate_sections_from_report_structure,
)

# Build report structure
title = create_title_page(
    title="Demographic Analysis",
    subtitle="Los Angeles County, 2024",
)

toc = create_table_of_contents(sections)
content = create_content_page(headline="Population Growth", body=narrative)
```

## PowerPoint Decks

```python
from siege_utilities.reporting import PowerPointGenerator

pptx = PowerPointGenerator()
# Build slides programmatically with charts and branding
```

## Charts

The chart generator wraps matplotlib and plotly with consistent styling:

```python
from siege_utilities.reporting import (
    create_bar_chart,
    create_line_chart,
    create_scatter_plot,
    create_pie_chart,
    create_heatmap,
    create_choropleth_map,
    create_bivariate_choropleth,
    create_marker_map,
    create_flow_map,
    create_dashboard,
)

# Bar chart
fig = create_bar_chart(data, x="county", y="population", title="Population by County")

# Choropleth map
fig = create_choropleth_map(gdf, column="population", title="Population Density")

# Bivariate choropleth (two variables on one map)
fig = create_bivariate_choropleth(gdf, x_column="income", y_column="education")

# Dashboard: pass a list of chart configs and a layout (no `data` arg)
fig = create_dashboard(charts=[bar_config, line_config, scatter_config], layout="2x2")
```

### Chart Type Registry

For extensible chart types:

```python
from siege_utilities.reporting import ChartTypeRegistry

registry = ChartTypeRegistry()
# Register custom chart types, query available types
```

### DataFrame-Driven Charts

Generate charts directly from a DataFrame:

```python
from siege_utilities.reporting import (
    generate_chart_from_dataframe,
    create_dataframe_summary_charts,
)

# Auto-generate summary charts for a DataFrame
charts = create_dataframe_summary_charts(df)

# Generate a specific chart type from DataFrame columns
# (x_column is a single column; y_columns is a list)
fig = generate_chart_from_dataframe(df, chart_type="bar", x_column="county", y_columns=["pop"])
```

## Client Branding

Multi-client reports with consistent branding:

```python
from siege_utilities.reporting import ClientBrandingManager

branding = ClientBrandingManager()
# Load client-specific colors, logos, fonts
# Apply branding to charts and reports
```

Branding configuration integrates with the Hydra config system:

```python
from siege_utilities.config import HydraConfigManager

with HydraConfigManager() as manager:
    branding = manager.load_branding_config("client_a")
    print(f"Primary color: {branding.primary_color}")
    print(f"Logo path: {branding.logo_path}")
```

## Hex Cartograms

Tile maps where each administrative unit is one hexagon. Three sizing modes available:

```python
from siege_utilities.reporting import (
    hex_tile_map,
    hex_tile_layout,
    Algorithm,
    Sizing,
    BUILTIN_LAYOUTS,
    register_layout,
)

# See what layouts are built in
print(BUILTIN_LAYOUTS)

# Create a hex tile layout from a source GeoDataFrame.
# Algorithm members: GREEDY, HUNGARIAN, ANNEALING (default), FORCE_DIRECTED, ILP.
layout = hex_tile_layout(gdf, algorithm=Algorithm.GREEDY)

# Render the hex cartogram. hex_tile_map takes a values Series plus the layout,
# not a GeoDataFrame + column name.
values = gdf.set_index("state")["population"]
fig = hex_tile_map(
    values,
    layout,
    sizing=Sizing.VALUE_PROPORTIONAL,   # EQUAL, VALUE_PROPORTIONAL, VALUE_SQRT
    title="US Population by State",
)

# Register a custom layout for reuse. The second argument is a mapping of
# name -> axial (q, r) hex coordinate, not a layout GeoDataFrame.
register_layout("my_layout", {"CA": (0, 0), "NV": (1, 0)})
```

## 3D Maps

Powered by pydeck (deck.gl):

```python
from siege_utilities.reporting import (
    ThreeDMapRenderer,
    create_3d_hexbin,
    create_3d_columns,
    PYDECK_AVAILABLE,
)

if PYDECK_AVAILABLE:
    # 3D hexbin aggregation (lat_col / lon_col; counts drive elevation)
    deck = create_3d_hexbin(
        df,
        lat_col="latitude",
        lon_col="longitude",
    )

    # 3D column map (value_col drives column height)
    deck = create_3d_columns(
        df,
        lat_col="latitude",
        lon_col="longitude",
        value_col="population",
    )
```

## IDML Export (InDesign)

For professional print production:

```python
from siege_utilities.reporting import IDMLExporter, SIMPLEIDML_AVAILABLE

if SIMPLEIDML_AVAILABLE:
    exporter = IDMLExporter()
    exporter.export_report_idml(report, output_path="report.idml")
```

## Survey Report Integration

Survey analysis results (Chains, Arguments) flow directly into the reporting system:

```python
from siege_utilities.survey import build_chain, chain_to_argument
from siege_utilities.reporting import Argument, TableType

# Build a crosstab chain
chain = build_chain(
    df, row_var="party", break_vars=["county"],
    table_type=TableType.SINGLE_RESPONSE,
    geo_column="county",
)

# Convert to a report-ready Argument (includes chart and narrative)
argument = chain_to_argument(
    chain,
    headline="Party ID by County",
    narrative="Democrats lead in metro counties.",
)
```

See [[Survey Analysis]] for the full survey workflow.

## Image Utilities

```python
from siege_utilities.reporting import decode_rl_image, show_rl_image, save_rl_image

# Decode a ReportLab image for display or manipulation
img = decode_rl_image(rl_image)
show_rl_image(rl_image)
save_rl_image(rl_image, "output.png")
```

## Output Directories

```python
from siege_utilities.reporting import get_report_output_directory

output_dir = get_report_output_directory()
# Returns the configured output path for reports
```

## What to Read Next

- **[[Survey Analysis]]** -- building the crosstab chains that feed into reports
- **[[Census Data Guide]]** -- the demographic data that gets visualized
- **[[Geocoding and Boundaries]]** -- the spatial data that powers choropleth maps
