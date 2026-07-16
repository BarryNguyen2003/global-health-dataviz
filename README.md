# Global Health Inequality — Tableau Dashboard

An interactive Tableau project exploring how health outcomes differ across countries, continents,
income levels, and sex — using the World Health Organization's Health Inequality Monitor data
(obesity, overweight, smoking, anaemia, thinness, and stunting).

**▶️ Interactive version on Tableau Public:** _link coming soon_

## The question

Health problems aren't spread evenly around the world. Which regions carry the heaviest burden?
Where do people smoke the most? And do different health problems tend to appear together? This
project turns the WHO's inequality data into visuals that make those gaps easy to see.

## What the dashboard shows

### 1. Where the burden sits — by continent

![Disease burden by continent](images/disease-burden-treemap.png)

A tree map of the affected population across every indicator, coloured by continent. The African
region (brown) occupies the largest area — anaemia and overweight prevalence stand out as the
biggest single blocks.

### 2. How it has changed over time (2000–2023)

![Health indicators over time](images/disease-trend-2000-2023.png)

A stacked area chart of the affected population by indicator. The total rises to peaks around 2010
and 2016. *(The sharp fall after 2018 likely reflects fewer countries reporting in recent years,
not a real drop — a caveat worth stating.)*

### 3. Smoking around the world

![Smoker population by country](images/smoker-population-map.png)

A choropleth map of smoker population by country (green = lower, red = higher). Most of Sub-Saharan
Africa and South America sit on the lower end, while a handful of countries stand out sharply.

### 4. Do anaemia and smoking go together?

![Anaemia vs smoking](images/anaemia-vs-smoking-scatter.png)

A scatter plot with a trend line and confidence band. There's a mild positive relationship — countries
with a larger smoking population tend to have a larger anaemia population — but the wide spread means
it's a weak association, not a clear cause-and-effect.

> Note: India is excluded from these views so its population size doesn't dominate the scale.

## Key findings

1. The **African region carries the largest share** of the affected population across most indicators.
2. **Overweight and anaemia** are the two most widespread conditions overall.
3. Smoking burden is **highly uneven** between countries, even within the same region.
4. Anaemia and smoking are **mildly, positively associated** across countries — worth noting, not conclusive.

## Data

World Health Organization — [Health Inequality Data Repository](https://www.who.int/data/inequality-monitor/data).
Indicators cover obesity, overweight, smoking, anaemia, thinness, and stunting, broken down by
country, continent, income level, education, and sex.

## Tools

Tableau (maps, tree maps, calculated fields, trend lines) · data prep in Excel.

## Files

- `Main_ASM2.twbx` — the packaged Tableau workbook (open in Tableau Desktop / the free Tableau Public app).
- `images/` — dashboard screenshots.

---

Built by Xuan Hoang Nguyen — Data Science & Marketing, Western Sydney University.
