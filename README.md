# Campus Atlas

[Explore the live report](https://yyeqw.github.io/campus-atlas/)

Compare 35,442 recorded home sales across 18 cities near 11 US universities. The report asks where typical prices are highest, how unusual transactions shift city rankings, and how market speed, yearly price changes and tax burdens vary by campus.

## Using the report

Choose a campus on the map or filter by closing year, bedrooms, price, basement status and distance. Copy the page address to share your settings. Compare any two cities independently.

Q1–Q6 keep fixed benchmarks. Q7–Q10 let you test bedroom counts, price limits, monthly volume and distance to campus. Insights covers price outliers and working with a coding agent.

## Implementation

Built with ChatGPT Codex in Work Mode using HTML, CSS and JavaScript. Papa Parse reads the original CSV in the browser. Leaflet displays campus market centers on CARTO tiles. Charts use CSS and SVG. GitHub Actions publishes the static site to GitHub Pages.

To run locally, serve the repository root with `python -m http.server 8000` and visit http://localhost:8000. Internet access is needed for CDN assets.

## Data

[College-town home sales, version 1.0 (2026)](docs/data_description_sheet.md), University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Collected March 2026. The main sample includes prices from $10,000 through $5 million. See Data and methods on the site for exceptions.
