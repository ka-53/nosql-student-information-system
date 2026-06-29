# 🎓 Student Information System — NoSQL Database Benchmark

> **NoSQL Databases Course · Academic Year 2025/2026**
> 
> A comparative performance analysis of 5 database management systems applied to a Student Information System, benchmarked across datasets of 250K to 1M records.

---

## 📊 Databases Compared

| Database | Type | Version | Use Case in This Project |
|---|---|---|---|
| **MySQL** | Relational | 8.0 | Baseline — normalised schema with foreign keys |
| **MongoDB** | Document Store | 6.0 | Denormalised documents with embedded grades |
| **Apache Cassandra** | Wide-Column | 4.1 | Query-first design, one table per access pattern |
| **Redis** | In-Memory Key-Value | 7.0 | Pre-computed results stored as hashes and JSON |
| **Neo4j** | Graph | 5.12 | Property graph with Cypher traversal queries |

---

## 🗂️ Project Structure

```
├── datasets/
│   └── dataset_250000/          # 25% dataset (smallest — included in repo)
│       ├── students.csv
│       ├── courses.csv
│       ├── enrollments.csv
│       ├── grades.csv
│       └── attendance.csv
│
├── notebooks/
│   ├── mysql.ipynb              # MySQL import + benchmark
│   ├── mongodb.ipynb            # MongoDB import + benchmark
│   ├── cassandra.ipynb          # Cassandra import + benchmark
│   ├── redis.ipynb              # Redis import + benchmark
│   ├── neo4j.ipynb              # Neo4j import + benchmark
│   └── main.ipynb               # Orchestrator — runs all 5 DBs
│
├── histograms/
│   ├── Q1_warm_mean.png         # Benchmark charts (one per query)
│   ├── Q2_warm_mean.png
│   ├── Q3_warm_mean.png
│   └── Q4_warm_mean.png
│
├── docker-compose.yml           # All 5 database containers
├── final_benchmark_results.xlsx # Raw timing data + confidence intervals
├── SIS_NoSQL_Report_FINAL.pdf   # Full project report (15+ pages)
└── README.md
```

---

## ⚡ Quick Start

### 1. Start all databases with Docker

```bash
docker-compose up -d
```

Wait ~30 seconds for Cassandra to initialise fully, then check status:

```bash
docker ps
```

### 2. Install Python dependencies

```bash
pip install pandas numpy scipy matplotlib \
            mysql-connector-python pymongo \
            cassandra-driver redis neo4j ipynb
```

### 3. Run benchmarks

Open Jupyter and run each notebook individually, **or** run the full experiment:

```bash
jupyter notebook main.ipynb
```

> **Note:** Each notebook follows the same structure: import CSV data → run 31 benchmark iterations (1 cold + 30 warm) → return timing results.

---

## 🔍 Queries Benchmarked

| Query | Description | Complexity |
|---|---|---|
| **Q1** | Find student profile by email | 1 entity, exact match |
| **Q2** | Get all grades for a student in a specific course | 2 entities, compound filter |
| **Q3** | Average grade & total absences per course in a department | 3 entities, GROUP BY + AVG + COUNT |
| **Q4** | Top 10 at-risk students (attendance < 75% AND avg grade > 4.0) | All entities, HAVING + ORDER BY + LIMIT |

---

## 📈 Key Results (Warm Mean, ms)

### Query 1 — Simple Lookup
| Dataset | MySQL | MongoDB | Neo4j | Cassandra | Redis |
|---|---|---|---|---|---|
| 250K | 0.280 | 0.369 | 3.040 | 0.497 | **0.179** |
| 500K | 0.279 | 0.384 | 4.559 | 0.464 | **0.184** |
| 750K | 0.315 | 0.347 | 18.236 | 0.325 | **0.189** |
| 1M | 0.295 | 0.357 | 6.308 | 0.488 | **0.310** |

### Query 4 — Complex Analytical (most interesting)
| Dataset | MySQL | MongoDB | Neo4j | Cassandra | Redis |
|---|---|---|---|---|---|
| 250K | 437.35 | 308.52 | 36.53 | 4.024 | **0.179** |
| 500K | 1063.35 | 597.05 | 61.88 | 8.848 | **0.181** |
| 750K | 1698.05 | 1126.37 | 86.19 | 10.405 | **0.194** |
| 1M | 2506.66 | 1126.37 | 105.40 | 11.873 | **0.267** |

> **Redis is 13,700× faster than MySQL on Q4 at 1M records.**  
> Neo4j outperforms both MySQL and MongoDB on all complex queries.

---

## 🐳 Docker Services

| Service | Port | Credentials |
|---|---|---|
| MySQL | `3306` | root / rootpassword |
| MongoDB | `27017` | root / rootpassword |
| Cassandra | `9042` | *(no auth)* |
| Redis | `6379` | *(no auth)* |
| Neo4j Browser | `7474` | neo4j / rootpassword |
| Neo4j Bolt | `7687` | neo4j / rootpassword |

---

## 🧪 Benchmark Methodology

- **31 runs** per query per database per dataset size
- **Run 1** → Cold run (no cache warm-up)
- **Runs 2–31** → Warm runs (cache populated)
- **Metric:** Mean of 30 warm runs + 95% Confidence Interval (Student's t-distribution)
- **Timing:** Python `time.perf_counter()`, reported in milliseconds

---

## 📋 Conclusions

| Scenario | Best Choice | Reason |
|---|---|---|
| Fast point lookups | **Redis** ≈ **MySQL** | In-memory vs indexed buffer pool |
| Write-heavy logging | **Cassandra** | Linear write scalability |
| Complex analytics | **Redis** / **Cassandra** | Pre-computation wins |
| Relationship traversal | **Neo4j** | Index-free adjacency beats JOINs |
| Scalability under load | **Redis** | Near-constant time regardless of size |

---

## 🛠️ Tech Stack

- **Python 3.11** · Jupyter Notebooks
- **Docker Compose** for containerised databases
- **Pandas** for data generation and pre-aggregation
- **Matplotlib + SciPy** for benchmarking and visualisation
- **Faker** for synthetic dataset generation