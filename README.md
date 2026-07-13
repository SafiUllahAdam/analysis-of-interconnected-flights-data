# Analyzing Flight Interconnected Data using GraphFrames

Graph analysis of the **US domestic flight network (January 2017)** with Apache Spark and GraphFrames.
Airports are vertices, routes are edges — the project asks one question in five ways: **which airports matter most?**

**Author:** Adam Asgher Shah · **Course:** Data Processing and Analytics (DPA)
**Stack:** Apache Spark 3.5.3 · PySpark · GraphFrames 0.8.4 · Delta Lake · Matplotlib / Seaborn

---

## Results at a glance

| Item                                           | Value                                                                                      |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Raw records (2017.csv)                         | 5,674,621                                                                                  |
| Flights analysed (January 2017, not cancelled) | 441,131                                                                                    |
| Airports (vertices)                            | 298                                                                                        |
| Routes (edges)                                 | 4,039                                                                                      |
| Graph density                                  | 4.56%                                                                                      |
| Triangles (directed 3-cycles)                  | 25,474                                                                                     |
| **Most important airport**                     | **ATL — #1 on degree (316), PageRank (12.41), betweenness (24,806) and triangles (2,936)** |

**Key findings**

1. Textbook **hub-and-spoke** network — half the airports have fewer than 10 routes; the top 10 hold 27% of all connectivity.
2. **Atlanta wins every metric**, so the composite ranking does not depend on how the metrics are weighted. ORD is second, then DFW and DEN.
3. Routes are **almost perfectly reciprocal** (in-degree ≈ out-degree for every hub).
4. Communities follow **geography, not airlines** — including a 6-airport Alaskan-panhandle cluster found with no geographic input.

---

## Repository contents

| File                                                  | Description                                                   |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| `Graphframes_ADAM_ASGHER_SHAH.ipynb`                  | Full analysis notebook (52 cells, outputs included)           |
| `Flight_Network_Analysis_Report_ADAM_ASGHER_SHAH.pdf` | 14-page research report — method, tables, figures, discussion |
| `README.md`                                           | This file                                                     |
| `input/2017.csv`                                      | **Not included** — see _Data_ below                           |

---

## Data

- **Source:** US Department of Transportation / Bureau of Transportation Statistics, on-time performance data, redistributed as _Airline Delay and Cancellation Data, 2009–2018_ (Kaggle).
- **File used:** `2017.csv` (~5.67 M rows, 28 columns, ~570 MB).
- **Not committed** to this repository because of its size. Download it and place it at `input/2017.csv`.
- **Filters applied:** month = January, year = 2017, `ORIGIN`/`DEST` not null, `CANCELLED = 0`. No imputation, no outlier removal.

---

## Reproduce

```bash
# 1. Java 11 (or 8/17) must be installed and on PATH
java -version

# 2. Python dependencies
pip install pyspark==3.5.3 delta-spark graphframes pandas matplotlib seaborn jupyter

# 3. Data
mkdir input && mv /path/to/2017.csv input/2017.csv

# 4. Run
jupyter lab Graphframes_ADAM_ASGHER_SHAH.ipynb   # then: Run All
```

The GraphFrames JAR (`graphframes:graphframes:0.8.4-spark3.5-s_2.12`) is pulled automatically by the Spark session
builder in the first cell, so no manual JAR setup is needed — an internet connection is required on first run.

---

## Method

Every metric is implemented **twice**: once by hand with Spark DataFrame operations / motif finding, and once with the
GraphFrames built-in. The two are then compared — that comparison is the point of the project.

| Metric                  | Custom implementation                                                                | Validation                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| In / out / total degree | `groupBy` on the edge table + left-join to vertices                                  | Matches `inDegrees` / `outDegrees` / `degrees` **exactly**                                                       |
| Triangle count          | Motif `(a)->(b); (b)->(c); (c)->(a)`, count ÷ 3                                      | `triangleCount()` — differs by a factor of **1.985 ≈ 2** (directed cycles vs undirected triangles), as predicted |
| Betweenness centrality  | Two-hop path count: motif `(a)->(b); (b)->(c)` with `a ≠ c`                          | No built-in; documented as an approximation (§6.4 of the report)                                                 |
| PageRank                | Iterative join/aggregate loop, d = 0.85, 20 iterations                               | `pageRank()` — identical ranking, constant ~4% scale offset, **zero rank inversions in the top 17**              |
| Communities             | —                                                                                    | `labelPropagation(maxIter=5)`                                                                                    |
| Composite importance    | Min–max normalisation, weights 0.4 PR / 0.3 degree / 0.2 betweenness / 0.1 triangles | —                                                                                                                |

**Figures:** degree distribution (histogram + log–log), top-15 leaderboards for all four metrics, metric correlation
heat-map, and a flight-volume heat-map for the top 30 airports.

---

## Limitations

- **One month only** — January is a winter month; summer leisure routes are under-represented.
- **Betweenness is approximated** — the two-hop proxy counts all two-leg paths, not shortest paths, so it flatters airports that simply have many routes.
- **Airline identity is dropped** — competing carriers on a city pair collapse into one edge; the graph describes the system, not any single airline.
- **Algorithms are unweighted** — `num_flights` is carried on every edge but never fed into PageRank, triangles or label propagation.
- **Label propagation is non-deterministic** at ties, so exact community sizes can shift slightly between runs; the four-way split (hub core / east / west+Pacific / Alaska) is stable.

---

## Citation

> Shah, A. A. (2026). _Analyzing Flight Interconnected Data using GraphFrames: A Graph Analysis of the US Domestic
> Flight Network (January 2017)._ Data Processing and Analytics course project.

**References:** Brin & Page (1998) PageRank · Dave et al. (2016) GraphFrames · Brandes (2001) betweenness ·
Raghavan et al. (2007) label propagation · Barabási & Albert (1999) scale-free networks.
Full list in the PDF report.

---

## Reproducibility notes

All numbers, tables and figures in the report are reproduced **unchanged** from the notebook's own outputs.
Pinned versions: Spark 3.5.3, GraphFrames 0.8.4-spark3.5-s_2.12. Shuffle partitions are set to the machine's default
parallelism, so runtime — but not results — will vary with hardware.
