# Real Estate Analytics

## English

### Overview
This project covers the full data workflow for the real estate market: scraping listings from a real estate website, cleaning the data, exploring it, building an interactive dashboard, and building a regression model to predict property prices.

About **80,000** house, apartment and land listings were scraped with Python (Selenium). After cleaning, the final datasets contain **52,996 apartments, 12,407 houses and 4,281 land listings**.

### Workflow
1. **Web scraping:** collecting listings with Python and Selenium
2. **Data cleaning and preprocessing:** handling duplicates, outliers and data types
3. **EDA and statistical analysis:** price distributions, relationships between features, comparisons by city and zone
4. **Dashboard:** an interactive Power BI report
5. **Modeling:** a regression model (scikit-learn) to predict property prices

### Datasets
| Dataset | Main columns |
|---|---|
| Apartments | city, zone, rooms, area, price per m², price, floor, building floors, renovated, new building, title deed, mortgage |
| Houses | city, zone, rooms, area, land area, price, renovated, title deed, mortgage |
| Land | city, zone, area, price per sot, price, title deed, mortgage |

### Dashboard (Power BI)
- KPI cards: number of listings, average price per m², average land price per sot, share of listings with a title deed
- Apartment listings and average price by city
- Relationship between room count and price
- New vs. old buildings, renovated vs. not renovated
- Average land price by city
- Number of houses by room count

### Model
A regression model was built to predict property prices.

### Project structure
```
Real_estate_analytic/
├── README.md
├── Dashboard/
│   ├── dashboard.pbix
│   └── dashboard.pdf
├── datasets/
│   ├── həyətevi_elanları.csv
│   ├── mənzil_elanları.csv
│   └── torpaq_elanları.csv
└── ML model/
    ├── PrepdatasetsforML.ipynb
    ├── MLmodel.ipynb
    └── Datasets for ML/
```

### Tools
Python, Selenium, pandas, numpy, matplotlib, seaborn, scikit-learn, Power BI

### How to use
1. Clone the repository.
2. Open `Dashboard/dashboard.pbix` in Power BI Desktop. If the data source path is broken, update it from **Transform data → Data source settings**.
3. Run `ML model/PrepdatasetsforML.ipynb` to prepare the data, then `ML model/MLmodel.ipynb` for the regression model.

### Author
**Hüseyn Əzimzadə**
GitHub: [huseynazimzade](https://github.com/huseynazimzade)

---

## Azərbaycanca

### Haqqında
Bu layihə daşınmaz əmlak bazarı üzrə tam data prosesini əhatə edir: elanların saytdan yığılması, datanın təmizlənməsi, təhlili, interaktiv dashboard-un qurulması və əmlak qiymətini proqnozlaşdıran reqressiya modelinin hazırlanması.

Python (Selenium) ilə təxminən **80 000** ev, mənzil və torpaq elanı yığılıb. Təmizləmədən sonra yekun datasetlərdə **52 996 mənzil, 12 407 həyətevi və 4 281 torpaq** elanı qalıb.

### İş axını
1. **Web scraping:** Python və Selenium ilə elanların yığılması
2. **Datanın təmizlənməsi və hazırlanması:** dublikatlar, outlier-lər və data tiplərinin düzəldilməsi
3. **EDA və statistik analiz:** qiymət paylanması, sütunlar arası əlaqələr, şəhər və zona üzrə müqayisə
4. **Dashboard:** Power BI ilə interaktiv hesabat
5. **Modelləşdirmə:** scikit-learn ilə qiymət proqnozu üçün reqressiya modeli

### Datasetlər
| Dataset | Əsas sütunlar |
|---|---|
| Mənzil | şəhər, zona, otaq sayı, sahə, 1 m² qiyməti, qiymət, mərtəbə, binanın mərtəbə sayı, təmirli, yeni tikili, çıxarış, ipoteka |
| Həyətevi | şəhər, zona, otaq sayı, sahə, torpaq sahəsi, qiymət, təmirli, çıxarış, ipoteka |
| Torpaq | şəhər, zona, sahə, sot qiyməti, qiymət, çıxarış, ipoteka |

### Dashboard (Power BI)
- KPI kartları: elan sayı, orta m² qiyməti, orta sot qiyməti, çıxarışı olan elanların faizi
- Şəhərlər üzrə mənzil elanları və orta qiymət
- Otaq sayı ilə qiymət arasında əlaqə
- Yeni və köhnə tikili, təmirli və təmirsiz müqayisəsi
- Şəhərlər üzrə orta torpaq qiyməti
- Otaq sayına görə həyətevi elanlarının sayı

### Model
Əmlak qiymətini proqnozlaşdırmaq üçün reqressiya modeli qurulub.

### Layihənin strukturu
```
Real_estate_analytic/
├── README.md
├── Dashboard/
│   ├── dashboard.pbix
│   └── dashboard.pdf
├── datasets/
│   ├── həyətevi_elanları.csv
│   ├── mənzil_elanları.csv
│   └── torpaq_elanları.csv
└── ML model/
    ├── PrepdatasetsforML.ipynb
    ├── MLmodel.ipynb
    └── Datasets for ML/
```

### İstifadə olunan alətlər
Python, Selenium, pandas, numpy, matplotlib, seaborn, scikit-learn, Power BI

### Necə istifadə etməli
1. Repozitoriyanı klonla.
2. `Dashboard/dashboard.pbix` faylını Power BI Desktop-da aç. Data mənbəyinin yolu pozulubsa, **Transform data → Data source settings** bölməsindən yenilə.
3. Əvvəlcə `ML model/PrepdatasetsforML.ipynb` ilə datanı hazırla, sonra `MLmodel.ipynb` ilə reqressiya modelini işlət.

### Müəllif
**Hüseyn Əzimzadə**
GitHub: [huseynazimzade](https://github.com/huseynazimzade)
