# Survey Analysis

The survey package implements a crosstab report engine modelled on the Quantipy hierarchy: View, Chain, Cluster, Stack. Runs on Python 3.11+ with pandas and weightipy.

## Installation

```bash
pip install "siege-utilities[survey]"
```

This installs weightipy, pandas, and scipy.

## Core Concepts

The hierarchy, from smallest to largest:

- **View** -- one cell statistic (count, percentage, confidence interval)
- **Chain** -- one crosstab (row variable x break variables)
- **Cluster** -- a named group of Chains forming one report section
- **Stack** -- a complete report (all Clusters plus a shared WeightScheme)

A Stack describes one fielding (one survey at one point in time). For tracking the same question across multiple fieldings, use a WaveSet.

## Building a Crosstab

```python
from siege_utilities.survey import build_chain
from siege_utilities.reporting.pages.page_models import TableType

chain = build_chain(
    df,
    row_var="party_id",
    break_vars=["county", "age_group"],
    table_type=TableType.SINGLE_RESPONSE,
    geo_column="county",
)

# chain.views contains the computed statistics
# chain.table_type records the analysis type
```

### Table Types

The `TableType` enum controls how the crosstab is computed and how it renders:

| TableType | Use when | Chart type |
|---|---|---|
| `SINGLE_RESPONSE` | One answer per respondent (party ID, gender) | Horizontal bar |
| `MULTIPLE_RESPONSE` | Multiple answers allowed (issues, media sources) | Grouped bar |
| `CROSS_TAB` | Two categorical variables crossed | Grouped bar or heatmap (>5 categories) |
| `LONGITUDINAL` | Same question tracked across waves | Line chart |
| `RANKING` | Ranked preferences | Horizontal bar (sorted descending) |
| `MEAN_SCALE` | Scale questions (1-10 ratings) | Bar with error bars |
| `BANNER` | Multiple break variables displayed as small multiples | Small-multiple bars |

## Weighting

RIM (Random Iterative Method) weighting adjusts survey responses to match known population targets:

```python
from siege_utilities.survey import WeightScheme, apply_rim_weights

scheme = WeightScheme(
    targets={
        "gender": {"Male": 0.48, "Female": 0.52},
        "age_group": {"18-34": 0.30, "35-54": 0.35, "55+": 0.35},
        "race": {"White": 0.60, "Black": 0.13, "Hispanic": 0.18, "Other": 0.09},
    },
)

weighted_df = apply_rim_weights(df, scheme.targets)
# apply_rim_weights takes the raw targets dict (scheme.targets), not the
# WeightScheme object. weighted_df now has a weight column that adjusts the
# sample to match targets.
```

If weighting does not converge (targets are contradictory or the sample is too sparse), `WeightingConvergenceError` is raised with diagnostics.

## Significance Testing

Test whether differences between groups are statistically significant:

```python
from siege_utilities.survey import column_proportion_test, chi_square_flag

# Both functions annotate the Chain in place and return it (not a separate
# result/flag object).

# Column proportion test (are two percentages significantly different?)
# Appends significance-letter markers to the Chain's Views.
chain = column_proportion_test(chain)

# Chi-square flag (is the overall distribution significantly different?)
# Sets chain.chi_square_significant and chain.chi_square_p.
chain = chi_square_flag(chain)
if chain.chi_square_significant:
    print(f"significant, p={chain.chi_square_p}")
```

## Rendering to Report Arguments

Chains convert to `Argument` objects that the reporting system can consume directly:

```python
from siege_utilities.survey import build_chain, chain_to_argument, stack_to_arguments
from siege_utilities.reporting.pages.page_models import TableType

# Single chain -> single Argument
chain = build_chain(df, row_var="party", break_vars=["county"],
                    table_type=TableType.SINGLE_RESPONSE, geo_column="county")

argument = chain_to_argument(
    chain,
    headline="Party ID by County",
    narrative="Democrats lead in metro counties by 12 points.",
)
# argument.chart contains the matplotlib figure
# argument.headline and argument.narrative are the text

# Full stack -> list of Arguments
from siege_utilities.survey import Stack, Cluster

cluster = Cluster(name="Demographics", chains=[chain1, chain2, chain3])
stack = Stack(name="Demographics Report", clusters=[cluster], weight_scheme=scheme)

arguments = stack_to_arguments(stack)
# One Argument per Chain, ready for the report generator
```

Chart type is selected automatically based on `TableType`:

- `SINGLE_RESPONSE` and `RANKING` produce horizontal bars
- `MULTIPLE_RESPONSE` produces grouped bars (not stacked -- stacked implies mutual exclusivity)
- `CROSS_TAB` produces grouped bars for 5 or fewer categories, heatmap for more
- `LONGITUDINAL` produces line charts
- `MEAN_SCALE` produces bars with error bars
- `BANNER` produces small-multiple bar charts

## Wave Management (Longitudinal Surveys)

For tracking the same questionnaire across multiple fieldings:

```python
from datetime import date
from siege_utilities.survey import Wave, WaveSet

waveset = WaveSet(name="2024 Tracker", waves=[
    Wave(id="W1", date=date(2024, 3, 1), df=df_march),
    Wave(id="W2", date=date(2024, 6, 1), df=df_june),
    Wave(id="W3", date=date(2024, 9, 1), df=df_sept),
])

# Compare the same question across waves
chain = waveset.compare_chain(row_var="party")
# chain.views is keyed by wave id
# A delta column is appended automatically showing change between waves
```

You can also use the standalone function:

```python
from siege_utilities.survey import compare_waves

# compare_waves takes a WaveSet (built as above), not a list of DataFrames.
comparison = compare_waves(waveset, row_var="party")
```

## Client Survey Registry

For managing multiple survey projects across clients:

```python
from siege_utilities.survey import ClientSurveyRegistry

registry = ClientSurveyRegistry()
# Register and retrieve survey configurations per client
```

## Complete Example

Putting it all together -- from raw survey data to a branded report:

```python
from datetime import date
from siege_utilities.survey import (
    build_chain, chain_to_argument,
    WeightScheme, apply_rim_weights,
    Stack, Cluster,
)
from siege_utilities.reporting.pages.page_models import TableType

# 1. Weight the data
scheme = WeightScheme(targets={
    "gender": {"Male": 0.48, "Female": 0.52},
    "age_group": {"18-34": 0.30, "35-54": 0.35, "55+": 0.35},
})
df = apply_rim_weights(raw_df, scheme.targets)

# 2. Build crosstabs
party_chain = build_chain(df, row_var="party", break_vars=["county"],
                          table_type=TableType.SINGLE_RESPONSE, geo_column="county")
issues_chain = build_chain(df, row_var="top_issue", break_vars=["age_group"],
                           table_type=TableType.SINGLE_RESPONSE)

# 3. Convert to report arguments
args = [
    chain_to_argument(party_chain, headline="Party ID by County",
                      narrative="Democrats lead in metro areas."),
    chain_to_argument(issues_chain, headline="Top Issues by Age",
                      narrative="Economy dominates across all age groups."),
]

# 4. Feed into the reporting system (see Report Generation guide)
```

## What to Read Next

- **[[Report Generation]]** -- turning Arguments into PDFs and PowerPoint decks
- **[[Political Data]]** -- political entities that survey data often references
