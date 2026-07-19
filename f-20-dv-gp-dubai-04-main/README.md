

# Data Visualization Webpage using D3.js

## Project Overview
This project is a **data-driven webpage** that visualizes **CO₂ emissions** trends using **D3.js**. The goal is to provide an **interactive and insightful** look at emissions data, helping users explore patterns and relationships through **dynamic charts and maps**. 

## Project Structure

### 1. `scripts/`
This folder contains all JavaScript files related to the visualizations.

#### **Charts (`scripts/charts/`)**
Each chart is categorized under different complexity levels:

- **BUBBLE_COMPLEX**
  - `BubbleChart.js` - Implements a bubble chart visualization.

- **BUTTERFLY_COMPLEX**
  - `butterfly.js` - Implements a butterfly-style visualization.
  - `LineChart.js` - Implements a line chart.

- **INCOME_COMPLEX**
  - `combochart.js` - Implements a combination chart.
  - `donutchart.js` - Implements a donut chart.
  - `map.js` - Implements a geographical map visualization.
  - `scatterPlot.js` - Implements a scatter plot.
  - `StackedAreaChart.js` - Implements a stacked area chart.

- `data.js` - Handles data fetching and preprocessing for visualizations.
- `main.js` - Main script that initializes and manages all visualizations.

### 2. `styles/`
Contains CSS files to style each chart and other components.

- `areachart.css` - Styles for the stacked area chart.
- `bubbleComplex.css` - Styles for the bubble chart.
- `butterfly.css` - Styles for the butterfly chart.
- `combochart.css` - Styles for the combo chart.
- `donutchart.css` - Styles for the donut chart.
- `income_complex.css` - Styles for income-related charts.
- `map.css` - Styles for the geographical map.
- `main.css` - Global styling for the webpage.

### 3. **Assets**
- Images (`.jpg`, `.png`) - Used for visual content in the webpage.


### 4. **Main HTML File**
- `index.html` - The main webpage where all visualizations are displayed.

### 5. **Documentation**
- `README.md` - This file, explaining the project structure.
- **Code Comments:** Each script file should include comments explaining key functions and logic.

---

## Setup & Installation

### Prerequisites
- Ensure you have **a modern web browser**.
- You need to have **a local server** or open `index.html` directly.

### Running the Project
1. Clone the repository from GitLab.
2. Open `index.html` in a browser to view the visualizations.

### Dependencies
- [D3.js](https://d3js.org/) - Used for creating visualizations.

---





