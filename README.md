# MARKET BASKET ANALYSIS AND CROSS SELL STRATERGY REPORT

**DATA SOURCE(AI-Prompt Synthetic Retail Transaction Dataset):** Simulated e-commerce transaction log covering 42 distinct products across grocery staples and consumer electronics, engineered with realistic basket co-occurrence patterns, unit costs, discounts, and order statuses (`Completed`, `Cancelled`, `Returned`) to mirror real-world retail dynamics.

**EXECUTIVE SUMMARY**

E-commerce teams often rely on intuition or raw sales volume when setting up "Frequently Bought Together" recommendations, risking wasted marketing spend on already popular items rather than true cross sell pairs. This Analysis revealed a 6.2x order spend gap between multi item and single item orders. Customers who pick more than one item spend ₦144.89k per order (Multi Item AOV), compared to ₦23.32K for single item orders (Single Item AOV). Also, 47.13% of all orders contain multiple items(Multi Item Order%), meaning more than half of all transactions are single item orders that is an immediate cross sell opportunity. Converting just 10% of these single item orders to add one more thing to their order, would generate ₦327.23M in incremental revenue without customer acquisition spend.

![Dashboard Overview](https://github.com/ebubeAtuanya/Market-Basket-Analysis/blob/main/Images/marketbasketOverview.png)

# DETAILED FINDINGS AND STRATEGIC PAIRINGS

Evaluating **861 unique product combinations** across **42 distinct products** (filtered to pairs with **200+ orders together** to remove low-volume statistical noise and focus on commercially scalable bundles) revealed four key pairings opportunity:

**1. High Volume Does Not Equal High Margin(Mama Gold Parboiled Rice 10kg and Kings Vegetable Cooking Oil 3L):** Despite our top pair products leading in volume (2492 orders together) with strong organic demand (7.82 lift) and ₦149,992,385M in revenue, but thin 16.1% profit margin. Nearly two thirds (64.86% Confidence) of customers who buy Mama Gold Parboiled Rice 10kg automatically add Kings Vegetable Cooking Oil 3L. Because customers already buy these essentials together naturally, the business should avoid spending on ads or discounts and instead promote via checkout placement to protect margins.

**2. High Margin Pair For Promotion(Logitech Wireless Optical Mouse and USB-C Multiport HDMI Hub):** This pair has strong customer affinity 4.70x(lift) with a healthy 45.9% profit margin across 219 orders together. Currently, only 11.45%(Confidence) of shoppers who buy Logitech Wireless Optical Mouse also add the USB-C Multiport HDMI Hub meaning more than half of the customers check out with out it. This creates a prime opportunity to grow attachment rates and lift basket size through a targeted 10-15% pair discount without hurting profitability.

**3. High Lift "Hidden Gem"(Lenovo Thinkpad14 and Logitech Wireless Optical Mouse):** Despite smaller overall store volume (0.48% Support and 245 orders together), this pair exhibits the strongest behavioral link catalog (14.15x Lift), with over half (53.15% Confidence) of Lenovo ThinkPad 14 buyers adding the Logitech Optical Mouse. Because its profit margin is thin (12.6%), discounting would erode profit. Deploy automated "Customers Also Bought" product page widgets to capture high intent add on sales at full prices.

**4.High Revenue Does Not Equal High Margin(Iphone pair 13 286Gb and Tempered Glass Screen Protector):** Despite moderate order volume (413 orders), this high ticket pairing generates the highest total pair revenue in the store (₦351,738,600.00M) with a massive 9.00x Lift and 54.85% Confidence(more than half of Iphone 13 256GB buyers add the Tempered Glass Screen Protector). Because its profit margin is thin (11.1%), discounting would wipe out profitability. Feature this pair prominently in full price suggestion in the shopping cart to boost total sales without cutting into its thin profit margin.

**DEFAULT: SORTED BY ORDERS TOGETHER(DESC)**

![Dashboard Overview](https://github.com/ebubeAtuanya/Market-Basket-Analysis/blob/main/Images/tableOverview.png)

# DATA MODELING & METHODOLOOGY 

To evaluate all product combinations dynamically without exploding the fact table, I built a Star Schema paired with a disconnected bridge table:

**. Star Schema:** Connected Fact_Sales to Dim_Products and Dim_Date via active one to many relationships.

**. Upstream ETL (Power Query):** Calculated post-discount net profit at row level (Line Profit = [Line Total] - ([Unit Cost] * [Quantity])), keeping downstream DAX aggregations fast and accurate.

**. Disconnected Combination Table ( Product Pair ):** Generated unique non-repeating pairs across all 42 distinct products using [ID_A] < [ID_B] (861 combinations), eliminating duplicate reverse pairs (A + B VS B + A) and self pairings.

**. Centralized Measure Table (_Measures):** Organized all dynamic KPIs, basket metrics, and scenario projections into a dedicated measure folder.

![Dashboard Overview](https://github.com/ebubeAtuanya/Market-Basket-Analysis/blob/main/Images/DataModel.png)

# LIMITATIONS & FUTURE SCOPE

**. Return & Cancellation Dynamics:** This analysis focuses exclusively on Completed orders to measure realized sales and margins. Incorporating Returned and Cancelled order patterns in future iterations would help identify product pairs with high return rates before promoting them in bundle campaigns.

**. Pairwise Combinations Only(2-Item Baskets):** This analysis evaluates two product pairings ( Product A + Product B ) rather than 3+ item bundles. Extending the model to multi-item association rules would uncover larger bundle opportunities.

**. Directional Confidence ( A-B VS B-A):** The disconnected Product Pair table Uses [ID A] < [ID B] to avoid duplicate rows, Confidence % is measured from Product A to Product B. Evaluating reverse directionality (Product B to Product A) would confirm which item acts as the primary anchor vs add on.

**. No Inventory or Stockout Tracking:** Historical co-occurrence counts past availability.  Items that experience stockouts during the period may have artificially lower Support% and Orders Together metrics. Future iterations could incorporate stock levels and live A/B testing to validate pair conversion rates.
