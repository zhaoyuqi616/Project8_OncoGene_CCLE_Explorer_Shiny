🧬 CCLE Explorer: Interactive Cancer Genomics
This project is a serverless, browser-based R Shiny application designed to explore the Cancer Cell Line Encyclopedia (CCLE). By leveraging WebAssembly, this tool allows researchers to visualize gene expression profiles and perform co-expression analysis directly in their browser—no R installation, server, or cloud subscription required.

🚀 Launch the Live App
📊 Key Features
Single Gene Profile: Visualize mRNA expression across hundreds of cell lines with sorted, easy-to-read bar charts.

Gene Correlation: Perform real-time co-expression analysis between any two genes (e.g., KRAS vs BRAF) with automated linear regression modeling.

Data Explorer: A searchable, filterable raw data table powered by DT for deep dives into specific cell line metrics.

CSV Export: Seamlessly download filtered datasets for downstream offline analysis.

🛠️ Roadmap: The Path to WebAssembly
Building a "Serverless Shiny" app requires a specific workflow to ensure the R-engine remains stable within a browser's memory limits.

Phase 1: Data Engineering
Standard CCLE datasets are massive. To optimize for the web:

Feature Selection: We filtered the dataset for high-variance genes to reduce the payload.

Serialization: Data was saved as a compressed .rds file to be read by the browser's virtual file system.

Phase 2: "Stability-First" UI Development
WebAssembly (WebR) has stricter dependency requirements than a local R installation.

Framework: Built using bslib with the "Flatly" Bootswatch theme for a modern look.

Optimization: We transitioned from heavy libraries (like ggplot2 or plotly) to optimized Base R for the plots. This ensures the app loads in seconds and never crashes due to missing system dependencies like MASS or Matrix.

UX Design: Implemented rotated labels (srt = 45) to handle long cell line names (e.g., SK-MEL-28_SKIN).

Phase 3: Shinylive Conversion
The app was "compiled" using the shinylive R package, which converts the R logic into a static app.json file that the browser can execute.

📖 Tutorial: Building your own Shinylive App
Follow this guide to deploy your own bioinformatics tools to GitHub Pages.

1. Environment Setup
Install the necessary R packages:

R
install.packages("shinylive")
install.packages("httpuv")
2. Project Organization
Place your app.R and your data file (e.g., ccle_tiny.rds) into a folder named my_app.

3. Export to WebAssembly
Run the following command in R. This creates a docs/ folder containing the static website files:

R
shinylive::export(
  appdir = "my_app", 
  destdir = "docs",
  pkgs = c("shiny", "bslib", "DT")
)
4. GitHub Deployment
Create a new repository (e.g., CCLE-Explorer).

Move the contents of the docs/ folder into the root of this new repo.

Push to GitHub:

Bash
git init
git add .
git commit -m "Initial Launch"
git branch -M main
git remote add origin https://github.com/zhaoyuqi616/CCLE-Explorer.git
git push -u origin main
In GitHub Settings > Pages, set the source to Branch: main and Folder: /(root).

🧪 Technical Stack
Language: R

Runtime: WebR (WebAssembly)

UI Components: shiny, bslib, DT

Deployment: GitHub Pages
