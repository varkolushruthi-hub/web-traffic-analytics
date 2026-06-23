# Task 3 - Web Traffic Analytics

## 📌 Internship
VirtualWorks Lab by Emogi — Data Analytics Internship

## 📝 Task Overview
Examined website traffic data to understand user behavior. Identified key metrics
such as page views, session duration, and drop-off points. Mapped user journeys
to uncover insights that can improve engagement.

## 🛠️ Tools & Libraries Used
| Tool | Purpose |
|---|---|
| Python 3 | Core programming |
| Pandas | Data manipulation & analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts |
| Jupyter Notebook | Development environment |

## 📂 Dataset
- 300 sessions, 11 features
- Key columns: Traffic Source, Device, Landing Page, Exit Page, Bounce, Converted
- 91 conversions (30.3%) | 105 bounces (35%)

## 🔍 Analysis Performed
1. Loaded and inspected dataset (300 rows, 11 columns)
2. Handled missing values in Pages_Visited and Session_Duration_Min
3. Calculated key metrics: bounce rate, conversion rate, avg session duration
4. Traffic source performance analysis
5. Device usage distribution
6. Landing page performance
7. Exit page / drop-off point identification
8. Conversion rate by traffic source
9. Bounce rate by device

## 📊 Key Findings

### 1. Email = #1 Conversion Driver
| Traffic Source | Conversion Rate |
|---|---|
| Email | 80.0% 🔥 |
| Social Media | 32.7% |
| Direct | 22.1% |
| Google | 21.7% |
| Referral | 15.4% |

### 2. Bounce Rate by Device
| Device | Bounce Rate |
|---|---|
| Tablet | 38.5% 🔴 |
| Mobile | 35.9% 🟡 |
| Desktop | 33.3% 🟢 |

### 3. Avg Session Duration by Source
| Source | Avg Duration |
|---|---|
| Social Media | 5.20 mins 🥇 |
| Email | 4.28 mins |
| Direct | 4.25 mins |
| Referral | 4.23 mins |
| Google | 3.79 mins |

### 4. Avg Pages Visited by Device
| Device | Avg Pages |
|---|---|
| Desktop | 5.10 🥇 |
| Mobile | 4.85 |
| Tablet | 4.72 |

### 5. Top Drop-off Pages
- Login, Dashboard, Features — highest exit rates

## 💡 Recommendations
1. **Invest more in Email campaigns** — 80% conversion rate is exceptional
2. **Optimize for Tablet users** — highest bounce rate needs UX fixes
3. **Improve Google landing pages** — most traffic but lowest session duration
4. **Fix Login & Dashboard pages** — highest drop-off points, likely UX issues
5. **Leverage Social Media** for engagement — longest session duration

## 📂 Files
| File | Description |
|---|---|
| `web_traffic_dataset.csv` | Raw web traffic dataset |
| `web_traffic_final.csv` | Analyzed final dataset |
| `web_traffic_analysis.ipynb` | Jupyter Notebook with full code |
| `web_traffic_overview.png` | All 4 charts combined |

## 📈 Results Summary
- Identified **Email as top converting channel** at 80%
- Found **Login & Dashboard as critical drop-off points**
- Desktop users most engaged: **5.10 pages/session**
- Overall conversion rate: **30.3%**
