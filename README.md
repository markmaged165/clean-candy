<!DOCTYPE html>
<html lang="en">
</head>
<body>
  <h1>Data Cleaning: 2017 Halloween Candy Hierarchy Survey</h1>
  <p class="muted">This README is based on the cleaning steps implemented in <code>Candy Template.ipynb</code>.</p>

  <div class="card">
    <h2>Project Overview</h2>
    <p>This project demonstrates a comprehensive data cleaning pipeline for a messy, real-world survey dataset. The objective was to transform raw, inconsistent survey responses into a structured format ready for Exploratory Data Analysis (EDA).</p>
    <p>The dataset consists of responses to the 2017 Candy Hierarchy survey, which includes personal information and candy preferences. The cleaning process focused on handling heavy missingness, standardizing text, and feature engineering.</p>
  </div>

  <div class="card">
    <h2>Data Cleaning Steps</h2>
    <h3>1. Handling Missing Values (Imputation)</h3>
    <ul>
      <li><strong>Age:</strong> Replaced missing values with the median age to maintain distribution integrity.</li>
      <li><strong>Gender:</strong> Standardized missing entries to <code>Didn't say</code>.</li>
      <li><strong>Going Out:</strong> Filled missing values with <code>Maybe</code>.</li>
      <li><strong>Candy Preferences (Q6):</strong> Used <code>Unknown</code> to fill gaps in candy ratings.</li>
    </ul>
  </div>

  <div class="card">
    <h2>Key Results</h2>
    <ul>
      <li>No <code>NaN</code> values remain.</li>
      <li>All data types verified for statistical analysis.</li>
      <li>Unified text entries allow accurate demographic grouping.</li>
    </ul>
  </div>

  <div class="card">
    <h2>Technologies Used</h2>
    <ul>
      <li><strong>Python 3</strong></li>
      <li><strong>Pandas:</strong> Data manipulation and mapping.</li>
      <li><strong>NumPy:</strong> Numerical operations.</li>
      <li><strong>FuzzyWuzzy:</strong> String similarity and text cleaning.</li>
    </ul>
  </div>
</body>
</html>
