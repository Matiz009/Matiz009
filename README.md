<p align="center"><img src="banner.svg" alt="Mati ul Rehman — AI for Earth Observation & Climate Resilience" width="100%"></p>

I'm a software engineer from Lahore, Pakistan. I use **satellite data and machine learning to understand floods, rainfall and air pollution**, the climate risks Pakistan lives with. I have 6+ years of coding, 3 of them professional (full-stack, automation, low-code), and I teach it too. I now apply that engineering to Earth observation: reproducible pipelines from Copernicus data to maps that people can act on.

**Long-term goal:** a research lab in Pakistan that turns geospatial data and AI into evidence for climate and water policy.

---

### 🛰️ Earth observation & geo-AI

| Project | What it does | Stack |
|---|---|---|
| **[Skardu glaciers: is the Karakoram Anomaly ending?](https://github.com/Matiz009/skardu-glaciers)** · [live](https://skardu-glaciers.vercel.app) | Area, front position, ice height and climate for the Baltoro and Biafo glaciers. Their area has barely changed since 1991, but from late 2018 to September 2026 the measured ice surface dropped **0.58 ± 0.08 m a year** at Baltoro and **0.70 ± 0.12 m** at Biafo, faster than the average since 2000. The recent record is under 8 years, too short to say the anomaly has ended. | ICESat-2, Landsat, NASADEM, ERA5-Land, Google Earth Engine, Python |
| **[Punjab wheat per cubic metre of water](https://github.com/Matiz009/punjab-wheat-water)** · [live](https://punjab-wheat-water.vercel.app) | Wheat produced per cubic metre of water consumed, for 37 district units. Irrigated districts ranged from **0.75 to 1.28 kg/m³** in 2023-24. A satellite cross-check barely agreed with that ranking (rank correlation **0.08**, against 0.40 the year before), so districts are grouped in thirds and the groups are indicative only. | FAO WaPOR v3, ESA WorldCereal, Google Earth Engine, Python |
| **[Lahore heat map](https://github.com/Matiz009/lahore-heat-map)** · [live](https://lahore-heat-map.vercel.app) | Ground temperature across 466 built-up squares of Lahore, by day and at night, over five summers. By day, squares with 10 points more tree cover were **0.7–1.0 °C** cooler; at night, the most crowded quarter was **1.9 °C** warmer than the least crowded. Of 87 squares that first looked hot, only **16** passed every check; about 572,000 people live in them. | Google Earth Engine, Landsat 8/9, MODIS, Node.js, Leaflet |
| **[Lahore smog, 2022–2026](https://github.com/Matiz009/lahore-smog-2026)** · [live](https://lahore-smog-2026.vercel.app) | Smog seasons compared with ground PM2.5 stations, Sentinel-5P NO₂, VIIRS fires and weather. On the same stations and days, October 2026 was **35 % cleaner** than 2025, but November barely changed (−5 %). NO₂ rose **40 %** within 10 km of central Lahore from spring to smog season, but not at 100–150 km. | openEO (CDSE), GeoPandas, Rasterio, OpenAQ, NASA FIRMS |
| **[Swat River flood, Aug 2025](https://github.com/Matiz009/swat-flood-exposure-2025)** · [live](https://swat-flood-exposure-2025.vercel.app) | Maps the flash flood's footprint (flood water vs debris/scour) along the Mingora–Kalam valley with Sentinel-1 radar, Sentinel-2 imagery and a Random Forest. Validated against UNOSAT: **26 of 35** damaged buildings fall inside the map, which flags under 1 % of the area (about 98× chance). | openEO (CDSE), GDAL, scikit-learn |
| **[2022 Sindh floods: flood extent map](https://github.com/Matiz009/sindh-flood-2022-sentinel1)** · [live](https://sindh-flood-2022-sentinel1.vercel.app) | Maps the August 2022 flood from Sentinel-1 radar change: about **12,700 km²** in the study area. Checked against Copernicus EMS maps in three areas: **95 % precision, 59 % recall**, so it is reliable where it shows flood but misses part of it, probably under crops. | Google Earth Engine, Node.js, GeoPandas, Rasterio |
| **[2022 Sindh floods: rainfall anomaly](https://github.com/Matiz009/wapor-sindh-floods-2022)** · [live](https://wapor-sindh-floods-2022.vercel.app/) | FAO WaPOR v3 precipitation over the Lower Indus: Jul–Sep 2022 reached **301 % of normal**. Checked against NASA IMERG: WaPOR gets the monthly timing right (**r = 0.93**) but is 29 % drier, mostly in August. | GDAL, ILWISPy, NumPy, IMERG |
| **[Pakistan flood segmentation](https://github.com/Matiz009/pakistan-flood-segmentation)** · [live](https://pakistan-flood-segmentation.vercel.app/) | Can a flood model trained on other countries map Pakistan's floods? A Sentinel-1 U-Net on Sen1Floods11 with all 28 Pakistan chips held out of training. IoU falls from **0.71** on the normal test chips to **0.38** on Pakistan, though it still beats simple radar thresholds there. Main causes: sandy-looking dry ground that resembles water, and flood water that is bright to the radar. | PyTorch, U-Net, Rasterio |

### 🧩 Products & software

| Project | What it does | Stack |
|---|---|---|
| **[Booking Risk Review for 1Now](https://github.com/Matiz009/1now-booking-risk-review)** · [live](https://1now-booking-risk-review.vercel.app/) | Fraud-review queue for direct car-rental bookings, built as a take-home for 1Now. A rule-based risk score with the evidence behind each signal; the operator approves, requests verification or declines. Playwright end-to-end tests, plus a documented plan and journey of directing Claude Code. | React, TypeScript, Vite, Playwright, Claude Code |
| **[MatricMate](https://matricmate.co)** | Exam-prep app for Class 9 & 10 (Matric) students in Pakistan. Built, tested with real users and launched end to end. | Android, mobile |
| **[SlotWatch](https://slotwatch-machine-minder.vercel.app)** | My own product: fleet and route operations for vending-machine operators, with hand-written row-level security and business logic. | Lovable, Supabase, PostgreSQL |

**Earlier work:** [BloodConnect](https://github.com/Matiz009/bloodconnect-flutter-app) (Flutter + Firebase donor matching) · [COVID-19 Pakistan map](https://github.com/Matiz009/covid19-pakistan-folium-map) (Folium) · [MERN hostel portal](https://github.com/Matiz009/mern-hostel-application-portal) · [Unity game scripts](https://github.com/Matiz009/unity-game-dev-scripts) · co-founded a student platform used by **30,000+** students.

### 🔬 Research interests
- **Earth observation for hazards:** flood mapping, SAR + optical fusion, exposure analysis
- **Air quality from space:** combining satellite, ground-station and weather data
- **Geospatial machine learning:** weak supervision, spatially honest validation, reproducible pipelines
- **Trustworthy software:** testing, reliability and human-centric AI

### 🧰 Tools
**Geospatial:** Sentinel-1/2/5P · Google Earth Engine · openEO · GDAL/OGR · GeoPandas · Rasterio · ILWISPy · QGIS · Copernicus DEM · ESA WorldCover · FAO WaPOR  
**ML & data:** Python · NumPy · scikit-learn · pandas · xarray · Matplotlib  
**Engineering:** React · Node.js · Flutter · Supabase · Azure · DevOps · Bubble · Lovable

### 📄 Publications
- Peer-reviewed paper in **software testing** (undergraduate research)

### 🎓 Background
- **BS Software Engineering**, COMSATS University Islamabad. Ranked **4th in class**, on scholarship.
- **Microsoft Certified:** Azure Administrator Associate · DevOps Engineer Expert · Azure AI Apps & Agents Developer Associate
- **Exploration of Copernicus and Sentinel Data**, ITC (University of Twente) and Geoversity, 2026
- **Top Rated on Upwork:** 100 % Job Success, 50+ projects delivered
- **IT Instructor & Manager**, Telecom Foundation (Lahore). Taught 20+ government-funded cohorts (NAVTTC, PSEB, PSDF) in full-stack and Python/AI development.

---

📫 [LinkedIn](https://www.linkedin.com/in/mati-ul-rehman-) · [Upwork](https://www.upwork.com/freelancers/~0193f3975eff0003a8) · open to MSc/PhD research opportunities and collaborations in Earth observation, geo-AI and climate resilience.
