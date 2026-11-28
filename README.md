# compassql-python

A Python port of [CompassQL](https://github.com/vega/compassql), the visualization recommendation engine behind [Voyager 2](https://github.com/vega/voyager2), originally written in TypeScript by the [University of Washington Interactive Data Lab](https://idl.cs.washington.edu/).

Given a table of data and a partial chart specification that may contain wildcards (for example, "pick the best mark for these two fields"), CompassQL enumerates the valid Vega-Lite charts, groups them, and ranks them by perceptual effectiveness. This port brings that engine to Python, working directly on pandas DataFrames, so it can be used server-side and in notebooks without a JavaScript runtime.

It was written by Julian Posey (Johns Hopkins University, Department of Applied Mathematics and Statistics) for a NIST-supported tool that recommends charts for tabular datasets in the [NIST Public Data Repository](https://data.nist.gov/). The port was developed with AI-assisted tooling (Claude Code), and its behavior is checked against the upstream test suite.

**Status:** the full pipeline (normalize → generate → nest → rank) is ported, targeting Vega-Lite v5. The test suite is ported from the upstream `test/*.test.ts` files. The port aims for behavioral parity with upstream; where upstream behavior looks surprising, the port keeps it (see [Parity notes](#parity-notes)).

## Install

```sh
pip install git+https://github.com/tposey28/compassql-python.git
```

For development:

```sh
git clone https://github.com/tposey28/compassql-python.git
cd compassql-python
pip install -e ".[dev]"
make test
```

Requires Python 3.10+ and pandas 2.x.

## Quick start

```python
import pandas as pd
from compassql import Query, Schema, recommend
from compassql.result import get_top_result_tree_item

df = pd.DataFrame({
    "Horsepower": [130.0, 165.0, 150.0, 140.0, 198.0, 220.0, 95.0, 97.0],
    "Origin": ["USA", "USA", "USA", "Japan", "USA", "USA", "Europe", "Japan"],
})
schema = Schema.build_from_data(df)

query = Query.from_dict({
    "spec": {
        "mark": "?",  # wildcard: let CompassQL choose the mark
        "encodings": [
            {"channel": "x", "field": "Horsepower", "type": "quantitative", "aggregate": "mean"},
            {"channel": "y", "field": "Origin", "type": "nominal"},
        ],
    },
    "chooseBy": "effectiveness",
})

result = recommend(query, schema)
best = get_top_result_tree_item(result["result"])
print(best.get_mark())   # "bar"
print(best.to_spec())    # a Vega-Lite spec, ready for Altair or vega-embed
```

`recommend()` returns `{"query": ..., "result": ResultTree}`. The result tree's leaves are fully enumerated `SpecQueryModel`s with no wildcards left. Use `compassql.result.iter_leaves()` to walk every ranked candidate in order, or `compassql.result.map_leaves()` to convert the whole tree (for example, with `to_spec()`).

`Schema.build_from_data()` tries to parse text columns as dates, so a plain text column such as `Origin` may print a pandas `UserWarning` about date parsing. It is harmless: columns that are not dates stay nominal.

Config keys can be given in upstream camelCase (`autoAddCount`) or snake_case (`auto_add_count`); unrecognized keys raise a warning rather than being silently dropped.

## Query format

As described in the CompassQL [vision paper](https://idl.cs.washington.edu/papers/compassql) and the [Voyager 2](https://idl.cs.washington.edu/papers/voyager2) paper, a CompassQL query is a JSON object (a dict in Python) with the following components:

- **Specification** (`spec`) describes a collection of queried visualizations. Its syntax follows [Vega-Lite](https://vega.github.io/vega-lite)'s single-view specification, but properties can be _enumeration specifiers_ (_wildcards_, such as `"?"`) describing values to enumerate.
- **Grouping/Nesting** (`groupBy` and `nest`) groups the queried visualizations into groups or hierarchical groups.
- **Ranking** (`orderBy` and `chooseBy`) orders the queried visualizations or chooses the top one from each group.
- **Config** (`config`) customizes query parameters; see [`src/compassql/config.py`](src/compassql/config.py).

Internally, the engine uses a collection of constraints to enumerate candidate visualizations from the specification, then groups and ranks them.

Two differences from a Vega-Lite spec are worth knowing:

- Most `spec` properties can hold wildcards, so a query describes a set of specifications rather than one.
- Since several encoding channels can be wildcards, Vega-Lite's `encoding` object is flattened into `encodings`, a list of encodings each with its own `channel`.

The [`examples/specs`](examples/specs) directory holds example queries, and [`src/compassql/query/query.py`](src/compassql/query/query.py) defines the `Query` structure.

## Differences from upstream

- **Language and data:** Python 3.10+ and pandas, instead of TypeScript and row-based JavaScript arrays. Build a schema with `Schema.build_from_data(dataframe)` instead of `cql.schema.build(data)`.
- **Naming:** functions and config fields use snake_case (`recommend`, `QueryConfig.auto_add_count`, `to_spec()`); the module layout follows upstream `src/` (`cql.xxx` maps to `compassql/xxx.py`).
- **Vega-Lite version:** Vega-Lite types are generated from the v5 JSON schema in `src/compassql/schemas/` with `make regen-types`. Do not edit `vegalite_types.py` by hand.

## Parity notes

The port keeps upstream behavior even where it looks like a bug, so that rankings match CompassQL:

- `DimensionScorer.get_score()` computes a score and then returns an empty list, as upstream does.
- The effectiveness scorers are built once at import with the default config, so the `preferred_*_axis` and `preferred_facet` settings in `QueryConfig` do not change scores, matching upstream. Making them take effect would change rankings.

Check upstream [vega/compassql](https://github.com/vega/compassql) before "fixing" anything that looks like a bug.

## Development

```sh
make install      # pip install -e ".[dev]"
make test         # pytest tests/ -v --tb=short
make regen-types  # regenerate Vega-Lite types from the v5 JSON schema
```

Tests mirror the source tree and are ports of the upstream `*.test.ts` files; `tests/fixture.py` provides the shared schema they are tuned to. The files in `examples/output/` are documentation from one engine version and are not run by the tests.

## License and credit

CompassQL was created by the University of Washington Interactive Data Lab; see the [vision paper](https://idl.cs.washington.edu/papers/compassql) and the [Voyager 2 paper](https://idl.cs.washington.edu/papers/voyager2). This port is distributed under the same BSD 3-Clause license (see [LICENSE](LICENSE)).
