# Olympic Games Performance Analytics

A Power BI and web-based analytics project for exploring Olympic athlete-medal performance across countries, sports, athletes, Summer and Winter Games, and host nations.

The project combines:

- A three-page interactive Power BI report
- Country-level drill-through analysis
- Athlete, sport, and age-profile analysis
- Data-quality validation of recorded athlete ages
- A browser-based HTML interface for maintaining the Excel source data

> **Important data note:** The dataset contains athlete-level medal records. In team sports, several athletes may be associated with the same team medal. The project therefore uses the term **athlete-medals** and should not be interpreted as an official Olympic country medal table.

## Project objectives

The solution was designed to answer the following questions:

- Which countries, sports, and athletes won the most athlete-medals?
- How did medal performance change across Olympic Games?
- Did host countries perform better than in the previous Games of the same type?
- Which sports contributed most to a selected country's medal performance?
- How do Summer and Winter performance profiles differ?
- In which sports are medal-winning athletes generally younger or older?
- Which age groups contribute the most medals in Summer and Winter Games?
- Are there records where the athlete age stored in the fact table does not align with the age derived from birth year and Olympic year?
- How can a non-technical user add, edit, validate, and export source records through a simple web interface?

## Solution components

### 1. Power BI report

The Power BI report contains three connected pages:

1. Performance Overview
2. Country Performance
3. Athlete, Sport, and Data Quality Insights

### 2. Web data editor

The HTML application provides a simple interface for loading the Olympic Excel workbook, maintaining records, and exporting an updated workbook.

The web interface is included in:

```text
web-interface/Web_Interface_Olympic_Dataset.html
```

## Power BI report pages

### 1. Performance Overview

The overview page provides a high-level view of the complete dataset.

**Key features**

- KPI cards for total athlete-medals, distinct medal-winning athletes, countries, and sports
- Top 10 countries by athlete-medals and medal type
- Host-nation performance compared with the previous comparable Games
- Top 10 sports with total medals and average medalist age
- Geographic map with bubble size representing athlete-medals per million population
- Map tooltips containing total medals, GDP per capita, and the country's top medal-winning sport
- Slicers for country, Games type, Olympic event, sport, and region

![Performance Overview](dashboard-screenshots/performance-overview.png)

### 2. Country Performance

This page is used as a country drill-through page from the overview.

**Key features**

- Selected-country rank
- Total athlete-medals
- Number of distinct medal-winning sports
- Average age of medalists
- Gold, Silver, and Bronze composition
- Medal performance by Olympic Games and medal type
- Sport-by-medal-type matrix with conditional data bars
- Separate Summer and Winter performance trends using small multiples
- Country and sport filters for focused analysis

![Country Performance](dashboard-screenshots/country-performance.png)

### 3. Athlete, Sport, and Data Quality Insights

This page combines athlete analysis, age-profile analysis, and data-quality validation.

**Key features**

- Top 15 athletes by total athlete-medals
- Athlete tooltip containing country, sport, and medal count
- Average medalist age and total medals by sport
- Athlete-medals by age band and Games type
- Analysis of sports with relatively younger or older medalists
- KPI cards for total records, age-mismatch flags, and mismatch rate
- Detailed table of records where stored age differs from expected age
- Expected age derived from athlete birth year and Olympic event year

![Athlete, Sport, and Data Quality Insights](dashboard-screenshots/athlete-sport-data-quality.png)

## Web interface

The browser-based Olympic Medal Data Editor allows a non-technical user to work with the Excel source workbook without directly editing worksheet IDs and relationships.

**Main capabilities**

- Load the Olympic Excel workbook from the user's computer
- Display medal records using readable athlete, country, event, sport, and medal names
- Search existing records
- Add new medal records
- Edit or delete existing medal records
- Add new athletes
- Add new sports
- Add new Olympic events
- Validate age and medal-count inputs
- Preserve dimension IDs and fact-table references
- Track pending changes
- Export a revised Excel workbook

![Olympic Medal Data Editor](web-interface/web-interface-preview.png)

### How the web interface works

The workbook is processed locally in the browser. The application does not upload the selected workbook to a remote server and does not overwrite the original file automatically.

The user workflow is:

```text
Load workbook
      ↓
Add or edit dimension records when required
      ↓
Add, edit, or delete medal records
      ↓
Export updated workbook
      ↓
Refresh the Power BI report
```

### Run the web interface locally

From the repository root, start a local web server:

```powershell
py -m http.server 8000
```

Then open:

```text
http://localhost:8000/web-interface/Web_Interface_Olympic_Dataset.html
```

The page uses SheetJS to read and export Excel workbooks in the browser.

## Data model

The report uses a star-schema model.

### Fact table

- `FactMedalVictories`

### Dimension tables

- `DimAthlete`
- `DimCountry`
- `DimMedalType`
- `DimOlympicEvent`
- `DimSport`

Each dimension has a one-to-many, single-direction relationship with the fact table.

## Key measures and calculations

The semantic model includes DAX for:

- Total athlete-medals
- Distinct medal-winning athletes
- Distinct countries and sports
- Average medalist age
- Summer and Winter athlete-medals
- Gold, Silver, and Bronze totals and shares
- Country ranking on a drill-through page
- Previous comparable Games performance
- Change versus the previous comparable Games
- Host-nation medals and host-nation uplift
- Athlete-medals per million population
- Top medal-winning sport by country
- Athlete country and sport tooltip text
- Age bands and age-band sorting
- Expected athlete age
- Recorded-age versus expected-age mismatch flags
- Age-mismatch rate

## Interactivity and usability

- Page navigation buttons
- Country drill-through
- Searchable slicers
- Standard and report-page tooltips
- Small multiples for Summer and Winter trends
- Conditional formatting in matrix visuals
- Dynamic filtering across country, sport, Games, medal type, and region
- Non-technical web interface for source-data maintenance

## Technologies used

- Power BI Desktop
- DAX
- Power Query
- Star-schema data modelling
- HTML
- CSS
- JavaScript
- SheetJS
- Microsoft map visual
- Git and GitHub

## Repository structure

```text
olympic-games-performance-analytics/
├── README.md
├── .gitignore
├── report/
│   └── Olympic Games Performance.pbix
├── dashboard-screenshots/
│   ├── performance-overview.png
│   ├── country-performance.png
│   └── athlete-sport-data-quality.png
├── web-interface/
│   ├── Web_Interface_Olympic_Dataset.html
│   └── web-interface-preview.png
└── data/
    └── README.md
```

The folders have explicit names:

- `dashboard-screenshots` contains screenshots of the Power BI report pages.
- `web-interface` contains the HTML application and its preview image.
- `report` contains the Power BI report file.
- `data` contains dataset documentation and, where redistribution is permitted, the source workbook.

## How to use the Power BI report

1. Clone or download the repository.
2. Open `report/Olympic Games Performance.pbix` in Power BI Desktop.
3. Update the Excel source path if requested.
4. Refresh the semantic model.
5. Use the overview page for global analysis.
6. Drill through from a country visual to the Country Performance page.
7. Use the final page to investigate athletes, sport age profiles, and age-quality flags.

## Key analytical findings

- Athlete-medal performance is concentrated among a relatively small group of countries.
- Summer Games contain substantially more athlete-medal records than Winter Games.
- Swimming, athletics, and rowing are among the sports with the highest medal volume.
- Several host nations performed better than in the previous Games of the same type.
- Medal-winning ages are concentrated mainly in the 20–29 age range.
- Age profiles differ by sport; some sports have relatively younger medalists while others have older medalists.
- Country performance can be examined in both absolute terms and relative to population.
- The age-quality analysis identifies records requiring review when stored and derived ages do not align.

## Data-quality methodology

Expected athlete age is calculated using:

```text
Olympic event year − athlete birth year
```

A mismatch does not always prove that the source record is incorrect. A one-year difference may occur because the dataset contains birth year rather than full date of birth, and the athlete's birthday may not yet have occurred at the time of the Olympic event.

For this reason, the report describes these records as **age mismatch flags** or **records requiring review**, rather than confirmed errors.

## Data limitations

- The dataset represents athlete-medals, not official country medal totals.
- Team medals can be represented by several athlete records.
- Population and GDP values are contextual and are not historical values for every Olympic year.
- Expected age is based on year-level information rather than complete birth and event dates.
- The dataset covers a limited number of Olympic Games, so long-term forecasting would not be statistically reliable.
- Exporting from the web interface creates a revised workbook; Power BI must be refreshed to display the changes.

## Potential improvements

- Replace Excel with Dataverse, SQL, or SharePoint for governed multi-user editing
- Trigger Power BI refresh after approved data changes
- Add authentication, approval workflows, and an audit history
- Store the identity and timestamp for every record change
- Build a separate official medal table that counts team medals once per country and event
- Add historical, year-specific population and GDP data
- Add sport-level change-driver analysis
- Add a decomposition tree for exploratory root-cause analysis
- Add accessibility improvements and a mobile report layout
- Add row-level security for country- or region-specific access
- Publish the web interface as a static site using GitHub Pages

## Publishing considerations

The HTML file can be committed to the repository like any other project file. GitHub Pages can also publish static HTML, CSS, and JavaScript files as a website.

Before publishing the repository publicly, verify that redistribution of the source Excel workbook and PBIX-contained data is permitted. When redistribution is uncertain, omit the source workbook and document the expected workbook structure in `data/README.md`.

## Disclaimer

This is a general Olympic Games analytics project. It is not an official Olympic medal table and is not affiliated with or endorsed by the International Olympic Committee or any company.
