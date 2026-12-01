# App Insights – Google Play Store Analytics (Tableau)

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Apps | 9,659 |
| Total Installs | 75.32 Billion |
| Total Reviews | 2.09 Billion |
| Average Rating | 4.19 |
| Total Categories | 33 |
| Apps Rated 4.0 and Above | 6,288 |

Installation and review measures account for repeated app records to reduce duplicate counting.

---

# 🟢 Basic-Level Questions

### Q1. What is the average rating of apps in the dataset?

**Answer:** The average rating is **4.19 out of 5**.

**Insight:** Applications generally receive favorable ratings. Developers should aim to achieve ratings above the market average by improving application quality and user experience.

---

### Q2. How many unique categories of apps are there?

**Answer:** There are **33 unique categories**.

**Insight:** The Google Play Store serves a diverse range of user requirements. Developers can explore less competitive categories to identify potential market opportunities.

---

### Q3. What is the distribution of app sizes?

**Answer:** Application sizes are grouped into different size ranges for analysis. The updated Size vs Installs visualization compares installation performance across these ranges rather than displaying the frequency distribution of application sizes.

**Insight:** A separate histogram using distinct app counts by size range would be required to determine the exact size distribution.

---

### Q4. How many free vs paid apps are there?

**Answer:**

| Type | Share of Apps |
|---|---:|
| Free | 92.19% |
| Paid | 7.83% |

**Insight:** Free applications dominate the market. Developers should consider freemium models, advertising, subscriptions, and in-app purchases as potential monetization strategies.

The displayed percentages differ slightly from 100% because distinct app counts across pricing classifications may overlap.

---

### Q5. What is the most common content rating?

**Answer:** **Everyone** is the most common content rating, with 7,250 free apps and 655 paid apps, representing 7,905 combined app counts.

**Insight:** Applications suitable for general audiences have the broadest representation in the dataset.

---

### Q6. What are the top 5 most installed apps?

**Answer:**

<img width="480" height="307" alt="Screenshot 2026-12-01 171814" src="https://github.com/user-attachments/assets/f05c7f83-fcea-4df9-85ca-22f4987d220e" />


**Insight:** All five displayed applications have reached the highest installation threshold available in the dataset. Other applications may share the same threshold.

The installation values represent reported download thresholds rather than exact installation counts.

---

### Q7. How many apps have a rating of 4.0 and above?

**Answer:** **6,288 distinct apps** have a rating of 4.0 or above, representing approximately 65.1% of the total distinct app names.

**Insight:** Maintaining a rating above 4.0 is an important quality benchmark in a competitive application market.

---

### Q8. What is the average number of reviews for free vs paid apps?

**Answer:**

<img width="302" height="176" alt="Screenshot 2026-12-01 171834" src="https://github.com/user-attachments/assets/540dcc7f-9fb9-454a-b453-69f66b9180f5" />


**Insight:** Free applications receive approximately 27 times more reviews on average than paid applications. Their lower entry barrier may contribute to a broader user base and greater review activity.

Paid application developers should encourage users to provide feedback and focus on delivering a strong value proposition.

---

### Q9. What is the average app size for each category?

**Answer:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d96cacdf-333e-4acb-8a89-992889836ae9" />


**Insight:** Among the ten displayed categories, Game has the highest average application size at **44.37 MB**, followed by Family at **28.32 MB** and Travel & Local at **24.65 MB**. Gaming applications generally require more storage due to graphics, animations, audio, and other multimedia assets.

**Recommendation:** Game developers should prioritize asset compression, efficient resource management, and on-demand content downloads to reduce application size without compromising functionality or user experience. Developers should establish category-specific size targets to improve accessibility for users with limited device storage.

---

### Q10. How many apps were last updated in 2018?

**Answer:** **6,287 distinct apps** have a recorded last-update date in 2018, representing approximately 65.1% of the total distinct app names.

**Insight:** Most applications in the dataset have relatively recent update dates within the historical period covered by the dataset.

---

# 🟡 Medium-Level Questions

### Q11. What is the correlation between installs and rating?

**Answer:** The binned installation analysis indicates a generally positive relationship between installation ranges and average ratings.

<img width="557" height="682" alt="Screenshot 2026-12-01 171902" src="https://github.com/user-attachments/assets/d27b4587-250d-4c5d-82a3-b979d332909b" />


Average ratings increase from approximately **4.11** in the lowest installation range to **4.41** in the 100M–500M range, before declining to 4.26 in the 1B+ range.

**Insight:** Applications with higher installation counts generally receive higher ratings. However, the relationship is not strictly increasing, and popularity alone does not guarantee customer satisfaction.

---

### Q12. Which app categories have the highest average rating?

**Answer:** Among the categories displayed in the updated Tableau visualization:

<img width="533" height="1030" alt="Screenshot 2026-12-01 171806" src="https://github.com/user-attachments/assets/ad3c98e3-9b20-4e4a-b4da-79ae31678520" />


**Insight:** Game and Social applications receive the highest average ratings among the displayed categories. Tools and Video Players have comparatively lower ratings, suggesting potential opportunities for improving user experience.

---

### Q13. How does the price of an app affect its average rating?

**Answer:**

<img width="1917" height="1035" alt="Screenshot 2026-12-01 171829" src="https://github.com/user-attachments/assets/abea4b2b-4e8a-46fc-8048-83692badd0d5" />


**Insight:** Average ratings remain relatively consistent for applications priced below $20. Higher-priced applications show greater variation in ratings.

---

### Q14. How are ratings distributed across content ratings?

**Answer:**

<img width="1247" height="1026" alt="Screenshot 2026-12-01 171907" src="https://github.com/user-attachments/assets/55184c18-e502-402f-8456-bb58e68040f4" />


**Insight:** Average ratings are relatively similar across content classifications. Adults Only 18+ applications have a comparatively high average rating, but their small sample size limits the reliability of this comparison.

The visualization compares average ratings rather than complete rating distributions.

---

### Q15. Which genres have the most apps with over 1 million installs?

**Answer:**

<img width="1917" height="1026" alt="Screenshot 2026-12-01 171840" src="https://github.com/user-attachments/assets/230c7766-adcf-4cc6-8ac3-01b326f0e869" />


**Insight:** Tools leads among the displayed genres, followed by Entertainment and Productivity.

These genres demonstrate significant potential for attracting large user bases. Developers should evaluate competition and unmet user requirements before entering these markets.

---

### Q16. How frequently do apps get updated?

**Answer:** The average time between application updates cannot be calculated using the available dataset.

The dataset contains only the `Last Updated` date and does not provide complete application release histories.

**Insight:** Historical version and release information would be required to calculate update frequency and evaluate maintenance practices.

---

### Q17. What is the impact of app size on installs?

**Answer:** The Size vs Installs visualization compares installation performance across application size bands.

The **75–100 MB** size band appears as the largest bubble in the updated visualization, indicating the highest displayed installation volume among the size bands.

**Insight:** Larger applications can also achieve substantial installation volumes. Application size alone is not sufficient to explain popularity.

Factors such as application category, functionality, performance, and user demand should also be considered. Comparing average installations per app within each size band would provide a more reliable assessment.

---

### Q18. Which apps have the most reviews, and what are their ratings?

**Answer:**

<img width="1917" height="1022" alt="Screenshot 2026-12-01 171848" src="https://github.com/user-attachments/assets/f1962a05-919b-43ef-94e9-bddecf224ce4" />


The maximum recorded review count per application is used to prevent duplicate records from inflating cumulative review totals.

Individual application ratings are not displayed in the updated Most Reviewed Apps visualization.

**Insight:** Social networking, communication, and gaming applications dominate the review rankings, demonstrating substantial user engagement.

---

### Q19. How does the content-rating distribution differ between free and paid apps?

**Answer:**

| Content Rating | Free | Paid |
|---|---:|---:|
| Everyone | 7,250 | 655 |
| Everyone 10+ | 290 | 31 |
| Mature 17+ | 375 | 18 |
| Teen | 984 | 52 |
| Adults Only 18+ | 3 | — |
| Unrated | 2 | — |

**Insight:** The Everyone classification dominates both free and paid applications.

Paid applications are particularly concentrated in general-audience classifications, while Adults Only and Unrated applications have minimal representation in the dataset.

---

### Q20. What are the top 5 categories by installs?

**Answer:**

| Rank | Category | Total Installs |
|---:|---|---:|
| 1 | Game | 13.97B |
| 2 | Communication | 11.04B |
| 3 | Tools | 8.10B |
| 4 | Productivity | 5.79B |
| 5 | Social | 5.49B |

The five displayed categories collectively account for approximately **44.39 billion reported installations**, equivalent to around 59% of the overall installation KPI, subject to possible overlap between category groups.

**Insight:** Game and Communication are the leading categories by installation volume. Tools, Productivity, and Social applications also demonstrate strong market demand.

---

# 🔴 Advanced-Level Questions

### Q21. Top 10 highest-rated apps: how do reviews and installs compare?

**Answer:** A minimum review threshold of **1,000 reviews** was applied to exclude applications with insufficient review activity.

All ten displayed applications have an average rating of **4.90**.

<img width="813" height="505" alt="Screenshot 2026-12-01 171854" src="https://github.com/user-attachments/assets/c198eb5e-1630-4226-af85-b3b7df558343" />


Installation counts are not displayed in the updated table.

**Insight:** Down Dog has the highest review count among the displayed applications. Applying a minimum review threshold improves the relevance of the highest-rated app analysis by excluding applications with very limited feedback.

Other qualifying applications may also share the same average rating.

---

### Q22. Trend of app updates over time: any patterns?

**Answer:**

| Year | Apps |
|---:|---:|
| 2010 | 1 |
| 2011 | 15 |
| 2012 | 26 |
| 2013 | 108 |
| 2014 | 203 |
| 2015 | 451 |
| 2016 | 779 |
| 2017 | 1,796 |
| 2018 | 6,287 |

**Insight:** The recorded last-update counts increase significantly toward 2018.

However, the visualization represents the distribution of applications by their most recent recorded update year, rather than the total number of updates released each year.

---

### Q23. How does average rating change with installs?

**Answer:**
<img width="557" height="682" alt="Screenshot 2026-12-01 171902" src="https://github.com/user-attachments/assets/c9437bd7-5a11-4f15-9aee-ae92ad8145f7" />


**Insight:** Average ratings generally increase as applications move toward higher installation ranges, reaching their highest value in the 100M–500M range.

The decline in the highest installation bands demonstrates that widespread popularity does not necessarily translate into greater user satisfaction.

---

### Q24. Sentiment analysis on app reviews

**Answer:** Sentiment analysis cannot be performed using the available application dataset because it contains review counts rather than individual review text.

The additional `googleplaystore_user_reviews.csv` dataset could be used to perform sentiment analysis in future project extensions.

**Insight:** Review sentiment analysis would help developers identify recurring customer complaints, feature requests, usability issues, and positive experiences.

---

### Q25. What is the relationship between genre and rating?

**Answer:** The updated Genre Ratings worksheet compares the average and median ratings across application genres.

<img width="793" height="1030" alt="Screenshot 2026-12-01 171858" src="https://github.com/user-attachments/assets/53b401d6-8a27-4fca-b35d-0c8811da4227" />


**Insight:** Events, Art & Design, and Books & Reference demonstrate relatively high average ratings among the displayed genres.

Dating applications have the lowest average rating among these genres, indicating potential opportunities to improve user satisfaction.

Comparing average and median ratings provides additional context regarding the influence of low-rated applications on overall genre performance.

---

## Conclusion

The Tableau analysis provides insights into application popularity, user satisfaction, review activity, pricing, content classifications, and market trends.

The restored workbook uses corrected installation and review aggregations and distinct application counts to reduce the impact of duplicate records. These improvements provide a more consistent representation of Google Play Store application performance.

The findings can support application developers in identifying market opportunities, improving product quality, developing pricing strategies, and increasing user engagement.

## Dataset Limitations

- Installation counts represent reported thresholds rather than exact downloads.
- Applications are identified using app names rather than unique package identifiers.
- Distinct application counts across different groups may overlap.
- The dataset contains only the most recent recorded update date.
- Review text, revenue, active users, and retention metrics are unavailable.
- Differences in cleaning and aggregation methods may produce minor variations across Tableau, Power BI, and Looker Studio implementations.
