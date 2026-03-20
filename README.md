# Research-Network-Analysis


## Overview
This tool performs network analysis on research networks to visualize co-authorship structures, identify key research communities, and track the community's evolution over time. It transforms raw bibliographic metadata (CSV) into an interactive, full-screen web-based visualization.

## Key Features

### 1. Data Processing & Network Construction
- **Automated Cleaning:** Parses complex author lists, handles name variations, and removes invalid entries.
- **Co-Authorship Graph:** Builds a network where nodes represent authors and edges represent collaboration relationships.
- **Author Profiling:** Aggregates statistics for each researcher, including total paper count, active years, primary research fields, and top collaborators.

### 2. Statistical Analysis
The tool calculates and reports key network metrics:
- **Productivity:** Top authors by paper count.
- **Influence (Betweenness Centrality):** Identifying "bridge" authors who connect different groups.
- **Connectivity (Degree Centrality):** Identifying the most collaborative authors.

### 3. Community Detection (Clustering)
- Uses **Greedy Modularity Maximization** to detect distinct research communities.
- Analyzes the "Fields of Study" of authors within a cluster to automatically name the group (e.g., "Computer Vision, Deep Learning").
- Identifies central figures ("leaders") within each community.

### 4. Interactive Visualization
Generates a standalone, shareable HTML file with featuring an interactive visualization with the following features:
- **Full-Screen Interactive Graph:** Zoom, pan, and drag nodes.
- **Smart Search:** Find authors by name or search for specific article titles within the graph.
- **Date-based Filtering:** A dropdown menu to filter the network by year, allowing you to visualize how the research network evolved over time.
- **Rich Tooltips:** Hover over any node to see detailed author stats, including their primary field, active years, and main collaborators.

## Installation & Setup

This project is managed with [uv](https://github.com/astral-sh/uv), but supports standard pip workflows as well.

### Option 1: Using `uv` (Recommended)
1. Install `uv` (if not already installed):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
2. Sync the environment (installs dependencies from `uv.lock`):
   ```bash
   uv sync
   ```

### Option 2: Standard Pip

```bash
pip install pandas networkx matplotlib pyvis scipy numpyIPython
```
## How to Use

### Configuration
1. Open `Main.ipynb`.
2. Locate the **Configuration** section at the top of the notebook.
3. Specify your input data path, ex:
   ```python
   DATA_SOURCE_FILE = 'data/data.csv'
   ```
4. Specify your output path, ex:
   ```python
   OUTPUT_FILE_HTML = 'out/all_papers_network_analysis.html'
   ```

### Running the Analysis
1. Run all cells in the Jupyter Notebook (`Main.ipynb`).
2. The script will output statistical tables (Top 10 Authors, Top Communities) directly in the notebook.
3. Parameters for the visualization are automatically injected into the final HTML file.

### Interacting with the Graph
1. Navigate to the output folder and open the generated HTML file in any modern web browser.
2. **Search:** Type an author's name or a keyword from a title in the search box and press Enter or click "Find".
3. **Filter:** Use the "Filter Year" dropdown to see the network state in a specific year. Select "Overall" to see the aggregate network.
