# Group 20 · Road injury in Australia

An interactive D3.js data story for COS30045 Data Visualisation. It explores road-injury hospitalisations in Australia from **2011 to 2021**, using AIHW hospital data published by BITRE (September 2023 release, [Hospitalised Injury](https://www.bitre.gov.au/resource/road-safety/hospitalised-injury)).

**Live website:** [datavisualgroupprojects.vercel.app](https://datavisualgroupprojects.vercel.app/)

## The five questions

| # | Question | Chart | File |
|---|----------|-------|------|
| 1 | How has the number of hospitalised injuries changed for each road-user type? | Multi-line chart | `js/charts/multi_line_chart.js` |
| 2 | Which states and territories have the biggest share of each road-user type? | Choropleth map | `js/charts/choropleth_map.js` |
| 3 | How does the spread of injuries across remoteness areas differ between First Nations and non-Indigenous people? | 100% stacked bar | `js/charts/stacked_bar_chart.js` |
| 4 | How does the length of hospital stay vary across age groups and road-user types? | Bubble scatter plot | `js/charts/scatter_plot.js` |
| 5 | How do age-group shares of hospitalisations vary from 2011 to 2021? | Heat map | `js/charts/heat_map.js` |

## Project structure

```
├── index.html              Page layout and text for all five charts
├── css/
│   ├── main.css            Site-wide styles, including the phone layout
│   └── chart4.css          Extra styles for chart 4 only (all rules start with #q4)
├── js/
│   ├── load_data.js        Loads the CSVs and shared helpers (window.G20)
│   ├── main.js             Connects the controls to the charts and redraws on resize
│   └── charts/             One file per chart (see table above)
├── data/                   The five CSVs the website reads (exported from KNIME)
├── knime/                  KNIME workflow, source Excel workbook, extra output
├── docs/                   Assignment brief, AIHW report and data dictionary (PDF)
├── vercel.json             Vercel settings (static site, no build step)
└── .vercelignore           Keeps knime/ and docs/ off the public website
```

## Run it locally

The page loads CSV files, so it needs a local web server. Opening `index.html` directly will not work.

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. In VS Code, the **Live Server** extension works as well.

## Updating the data

1. Open `knime/COS30045 group.knwf` in KNIME and change the workflow.
2. Export the chart CSVs into `data/`, keeping the same file names. The names are listed in `G20.FILES` in `js/load_data.js`.
3. Reload the page to check the charts.

## Working as a team and deploying

The site is static: Vercel serves the files as they are, with no build step. Vercel redeploys automatically when new commits reach the GitHub repo it is connected to.

```sh
git pull origin main        # 1. get everyone's latest work first
# ...make and test your changes...
git add .
git commit -m "what you changed"
git push origin main        # 2. share with the team (and trigger Vercel)
```

To see whether a deploy worked, open the project on [vercel.com](https://vercel.com/dashboard) and go to **Deployments**. The latest one should say **Ready**.

## Mobile layout

The charts use an SVG `viewBox`, so they shrink to fit any screen. Below a container width of **550px**, each chart switches to a separate phone layout with larger text (`isMobile` in each chart file). The CSS has breakpoints at **700px** (controls stack, legends become two columns) and **380px** (tighter padding for small phones). The layout was tested at the 20 most common phone sizes, 320–440px wide, plus landscape and desktop. Please re-check on a phone-sized window (browser DevTools → device toolbar) after changing a chart.

## Notes on the data

- Counts are **hospital separations**, not unique people. One person can be counted more than once.
- The figures are counts and shares, not population rates.
- Victoria (2012) and NSW (June 2017) changed their counting rules, so years before and after are not directly comparable.
- Some small state values are **Not published** (suppressed by AIHW/BITRE for privacy). They are shown hatched on the map.

## Credits

Data: AIHW National Hospital Morbidity Database, published by BITRE (2023). Map boundaries: [rowanhogan/australian-states](https://github.com/rowanhogan/australian-states). Built with [D3.js](https://d3js.org/) v7.9.0. Code was written with GenAI assistance.
