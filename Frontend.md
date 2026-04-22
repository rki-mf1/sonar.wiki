# Frontend User Guide

The **Sonar Frontend** is a web interface for non-technical users to explore, filter, and visualize genomic data stored in the Sonar database.


## Overview

The frontend is built with **Vue 3** + **Vite** and communicates with the sonar-backend REST API. It provides three main views:

| View | Description |
|---|---|
| **Home** | Select organism, reference genome, and dataset to explore |
| **Table** | Browse all samples in a paginated table with filtering and export |
| **Graph** | Visualize the filtered dataset as interactive charts |

---

## Getting Started

### Prerequisites

- A running [sonar-backend](https://github.com/rki-mf1/sonar) instance
- Node.js (e.g. via `conda create -n sonar-frontend nodejs`)

### Installation

```bash
git clone https://github.com/rki-mf1/sonar.git
cd sonar/apps/frontend
npm install
```

### Development

```bash
npm run dev
```

The backend URL defaults to `http://localhost:8000/api/`. To override it, edit `sonar/apps/frontend/.env.development`.

### Production Build

Set the backend URL first:

```bash
# Option A: via file
echo "VITE_SONAR_BACKEND_ADDRESS=https://myserver.com" > .env.production

# Option B: inline
VITE_SONAR_BACKEND_ADDRESS=https://myserver.com npm run build
```

Then build:

```bash
npm run build
```

Output files are placed in `./dist/`. Copy them to the backend's static directory:

```bash
mkdir -p ../backend/work/frontend/dist
cp -r dist/* ../backend/work/frontend/dist
```

---

## Page-by-Page Guide

### Home Page

> **Select your dataset before exploring**

<!-- Screenshot: Home page with organism/reference/dataset dropdowns -->
<img width="599" height="673" alt="home-select-dataset" src="https://github.com/user-attachments/assets/427ce332-4d8e-437e-bc40-c11cf8bc7903" />

When you open the application, you are presented with the **Home page**. Here you configure your working dataset by selecting:

| Field | Description |
|---|---|
| **Organism** | The pathogen you want to explore (e.g. *Severe acute respiratory syndrome coronavirus 2*) |
| **Reference Accession** | The reference genome associated with the selected organism (e.g. `MN908947.3`) |
| **Datasets** | One or more data sources available in the database |

Once your selection is complete, click **Proceed** to open the Table View.

> **Note:** The dropdowns are populated from the database automatically. If no organisms appear, check that your sonar-backend is running and accessible.

---

### Table View

> **Browse, filter, and export your samples**

#### Sample List

<!-- Screenshot: Table view showing the full list of samples -->
<img width="1172" height="902" alt="table-2-table-list" src="https://github.com/user-attachments/assets/01862765-941b-4664-9eb6-579c13688c36" />


The Table View is the first analysis page you see after selecting a dataset. It displays all samples in a **sortable, paginated table**. From here you can:

- **Sort** by any column
- **Export** the current view using the Export button (CSV)
- **Click any row** to open the detailed sample view

#### Sample Detail

<!-- Screenshot: Sample detail view after clicking a row -->
<img width="761" height="849" alt="table-3-sample-select" src="https://github.com/user-attachments/assets/2e999285-ee1e-41d4-9502-e2eee5cbca64" />

Clicking a row opens the **Sample Detail** panel, which shows:

- All metadata properties associated with that sample
- The complete genomic/proteomic mutation profile

#### Filter Bar

<!-- Screenshot: Filter bar with collection time range, lineage, and profile filters -->
<img width="1071" height="203" alt="table-4-filter-bar" src="https://github.com/user-attachments/assets/636b2f45-4324-4193-ad81-b3190ff65299" />


The top of the Table View contains a quick-access **Filter Bar** with the following filters:

| Filter | Description |
|---|---|
| **Sample Collection Time Range** | Restrict samples by collection date range |
| **Lineage** | Filter by lineage (supports sublineage search for SARS-CoV-2) |
| **DNA / Amino Acid Profile** | Filter by nucleotide or amino acid mutation (e.g. `C26270T`, `S:G339D`) |

A **sample counter** on the side shows how many samples currently match the active filters.

#### Advanced Filters

<!-- Screenshot: Advanced filter panel with AND/OR/Group logic operators -->
<img width="914" height="674" alt="table-5-adv-filter-bar" src="https://github.com/user-attachments/assets/e5be50b3-33d5-4990-ae3e-9c7eed705c77" />


For complex queries, the **Advanced Filter** panel allows you to filter by any property stored in the database using full boolean logic:

| Operator | Behaviour |
|---|---|
| **AND** | All conditions must be satisfied |
| **OR** | At least one condition must be satisfied |
| **Group** | Nest conditions for grouped logic |

Filters also support **Include / Exclude** toggling, so you can e.g. show all samples that do *not* carry a specific mutation.

---

### Graph Page

> **Visualize your filtered dataset with interactive charts**

#### Overview

<!-- Screenshot: Graph page overview with interactive charts -->
<img width="1099" height="928" alt="plot-1-page" src="https://github.com/user-attachments/assets/01d61c91-72e3-4c15-a9cc-8f1c0d6215ca" />


The **Graph Page** visualizes your filtered dataset as interactive charts. All filter features from the Table View remain available, so you can refine what data appears in the graphs.

#### Default Chart: Number of Samples per Calendar Week

<!-- Screenshot: Bar chart showing number of samples per calendar week -->
<img width="1055" height="334" alt="plot-2-numberofsample" src="https://github.com/user-attachments/assets/4934c1bf-7cb4-42a0-966f-0680ec3b1cdb" />


This default chart shows the **total count of samples collected per calendar week**, giving an overview of sequencing activity over time. The chart is interactive and resizable.

#### Default Chart: Distribution of Lineages per Calendar Week

<!-- Screenshot: Stacked chart showing distribution of lineages per calendar week -->
<img width="1069" height="658" alt="plot-2-distribution" src="https://github.com/user-attachments/assets/f18589cc-e3eb-4b45-a8c6-e2fd5cc041f4" />

This default stacked chart shows how **lineages are distributed across calendar weeks**, making it easy to track the spread and dominance of specific variants over time.

#### Custom Graphs

<!-- Screenshot: Custom graph creation interface -->
<img width="932" height="541" alt="plot-3-create-graph" src="https://github.com/user-attachments/assets/a704cce9-b448-475c-b124-1cd3397fcfb0" />


Beyond the default charts, you can **create custom graphs** from any data field available in the database. This provides full flexibility to generate visualizations suited to your specific analysis or reporting needs.

