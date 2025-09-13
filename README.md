# Airlines-Sentimental-Review-Dashboard
The Airline Review Dashboard, created in Tableau, provides a detailed analysis of passenger feedback across various airline services. By visualizing ratings for seat comfort, cabin crew, food, entertainment and overall experience, the dashboard allows comparison across different aircraft types, offering valuable insights into customer satisfaction and service quality.

## Dataset Overview
[ba_reviews.csv](https://github.com/user-attachments/files/22311271/ba_reviews.csv)  
[Countries.csv](https://github.com/user-attachments/files/22311272/Countries.csv)

**Key Fields:** Date, place, aircraft, traveller_type, seat_type, rating, seat_comfort, cabin_staff_service, food_beverages, ground_service, value_for_money, entertainment.

## Tools
Tableau

## Data Preparation
Imported two datasets into Tableau: ba_review.csv (containing airline review details) and countries.csv (containing country information).  

**Data Cleaning** - All the missing data and duplicate entries were removed.  

**Connection -**
1. Established a relationship between the two datasets using the _Place_ column from ba_review.csv and the _Country_ column from countries.csv.
2. The join condition used was “=” (equals), ensuring each review is correctly mapped to its respective country.
3. This allowed geographical insights such as average ratings by country to be visualized on the map.

## Key Features of Dashboard
1. **Overall KPIs:** Displays average overall rating along with key service ratings such as cabin staff service, entertainment, food & beverages, ground service, seat comfort and value for money.
2. **Geographical Analysis:** An interactive map showing average overall ratings by country, highlighting regional differences in customer satisfaction.
3. **Time Trend:** A line chart tracking average overall ratings by month (2016–2023), helping identify trends and fluctuations over time.
4. **Aircraft Comparison:** Bar charts comparing average overall ratings by aircraft type along with the number of reviews, enabling quick identification of top- and low-performing aircraft models.
5. **Filter Options:** Dynamic filters for metric selection, traveller type, seat type, aircraft group, continent, and date range, allowing users to drill down into specific customer segments and conditions.

<img width="1170" height="839" alt="Airline_review_dashboard_tableau" src="https://github.com/user-attachments/assets/4db572b2-9fd6-4e0c-8979-8979c6d088e7" />

## Insights and Outcomes
1. Average overall rating is 4.2, but specific service ratings are lower: Cabin Staff (3.3), Food (2.4), Entertainment (1.4). This shows clear service gaps.
2. Geographical analysis (map) shows how ratings differ by country → some regions are more satisfied than others.
3. Time trend (2016–2023) shows fluctuations in customer ratings, possibly linked to operational or external events (e.g., pandemic years).
4. Aircraft comparison reveals which aircraft types (e.g., Boeing 747-400 with 4.7) deliver higher satisfaction, while others (e.g., A321 with 3.6) perform worse.
5. Filters (traveller type, seat type, continent, aircraft group) allow deeper insights into which customer groups are satisfied/dissatisfied.

## Business Implications
1. With Food (2.4) and Entertainment (1.4) dragging down overall ratings, airlines should prioritize investments in meal quality and in-flight entertainment systems to close the service gap and boost customer loyalty.
2. Since satisfaction differs by country, airlines can adapt services to regional preferences (e.g., localized meal options, language support) to improve ratings in underperforming regions.
3. Fluctuations across 2016–2023 highlight the need for continuous monitoring of customer feedback. Airlines can implement responsive strategies during crisis periods (like the pandemic) to sustain customer trust.
4. Higher satisfaction on Boeing 747-400 (4.7) suggests these models offer better comfort or service, while lower scores on A321 (3.6) indicate areas for improvement. Airlines should either upgrade service on low-performing aircraft or reallocate high-performing models to key routes.
5. By analyzing traveller type and seat class, airlines can tailor offerings for different customer groups (e.g., premium services for business travellers, value-driven improvements for economy). This helps in targeted service enhancements rather than one-size-fits-all solutions.

Dashboard link - https://public.tableau.com/views/AirlineReviewsDashboard_17437475084370/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
