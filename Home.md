For more details , please refer the 

**README ETL Workflow.docx** file in **Code** session.

🛠️ The Ultimate PDI Workflow Build Guide (Step-by-Step, UI Focused)
This transformation is built around three parallel streams: POS Sales (GBP), Online Sales (EUR), and Market Rates (Lookup), which are then combined and processed.

1. Phase 1: Extraction & Unification
A. POS Sales Stream (SQLite/GBP)
Extract POS Sales (LiteSQL) (Table Input)

Double-click the step.

Select your SQLite database connection.

Enter your SELECT query (e.g., SELECT Sale_ID, Sale_Date, Product_Item, Amount, Cost FROM pos_sales;).

Convert POS Date to Date Type (Select Values)

Meta-data Tab: Click Get fields to change.

Find the Sale_Date field.

Change the Type column value to Date. This is critical for joining.

Standardize POS Fields (Select Values)

Select & Alter Tab: Click Get fields.

Ensure the fields are present in the order they will be merged (e.g., Sale_ID, Sale_Date, Product_Item, Amount, Cost).

Add GBP Currency (Add Constants)

Add Field:

Name: Source_Currency

Type: String

Value: GBP

B. Online Sales Stream (MySQL/EUR)
Mysql online sales (Table Input)

Double-click the step.

Select your MySQL database connection.

Enter your SELECT query (e.g., SELECT Sale_ID, Sale_Date, Product_Item, Amount, Cost FROM online_sales;).

Standardize Online Fields (Select Values)

Use the Select & Alter Tab to ensure the field names, types, and order exactly match the POS stream's fields (Step 3).

Add EUR Currency (Add Constants)

Add Field:

Name: Source_Currency

Type: String

Value: EUR

Combine Sales Data (Append Streams)

Connect the output of Add GBP Currency (First Stream) and Add EUR Currency (Second Stream) to this step.

No configuration is needed if the field metadata matches.

2. Phase 2: Enrichment & Cleansing (The Fixes)
A. Market Rates Cleansing Path (The Lookup Stream)
Load Market Rates (CSV) (CSV File Input)

Content Tab: Specify the file path for daily_rates.txt.

Fields Tab: Click Get Fields.

CRITICAL FIX: For the EUR_to_USD and GBP_to_USD fields, manually change the Type column value to String. This prevents the step from failing on the "Error" text.

Convert Rates to String (Select Values)

Meta-data Tab: Confirm the GBP_to_USD field's Type is String.

Cleanse GBP Rate (Replace in string)

CRITICAL FIX: Configure the step to replace the error text:

In stream field: GBP_to_USD

Out stream field: GBP_to_USD

use RegEx: Y

Search: ^.*Error.*$ (This matches "Error" regardless of hidden spaces or characters).

Replace with: 1.20 (A valid numeric string for the fallback rate).

Convert Rates to Number (Select Values)

CRITICAL FIX: Meta-data Tab:

Find EUR_to_USD and change Type to Number.

Find GBP_to_USD and change Type to Number.

This completes the lookup data preparation.

B. Order Control and Lookup
Wait for Rates Load (Block this step until steps finish)

Draw Hop: Draw a hop from Combine Sales Data to this step (This is the Main Stream).

Configuration: Click Get steps.

Ensure the only step listed is Convert Rates to Number. This forces the lookup data to finish loading before the sales data proceeds.

Lookup Exchange Rate (Stream Lookup)

Draw Hops (Order is Critical!):

Hop 1 (Lookup Stream): From Convert Rates to Number to Lookup Exchange Rate. (Draw this first).

Hop 2 (Main Stream): From Wait for Rates Load to Lookup Exchange Rate.

Configuration:

Lookup step: Select Convert Rates to Number.

Key(s) to look up the value(s):

Field (Main Stream): Sale_Date

LookupField (Lookup Stream): market_date

Specify the fields to retrieve: Click Get lookup fields and select EUR_to_USD and GBP_to_USD.

3. Phase 3: Transformation & Load
Filter by Currency (Filter Rows)

Condition: Source_Currency = EUR (Select the (String) option).

True Destination: Calc EUR to USD

False Destination: Calc GBP to USD

Calc EUR to USD / Calc GBP to USD (Calculator)

New field: Sale_Amount_USD

Calculation: A * B

Field A: Amount

Field B (EUR): EUR_to_USD

Field B (GBP): GBP_to_USD

Recombine Calculated Data (Append Streams)

Merge the outputs of the two Calc... steps.

Final Field Selection (Select Values)

Select & Alter Tab: Rename: Find Source_Currency and set Rename to as Source_System (if that's the name in your MySQL table).

Remove Tab: Click Get fields to remove and select the now-redundant fields: EUR_to_USD and GBP_to_USD.

Load Fact Profitability (Table Output)

Configuration: Select your MySQL database connection and the target table, fact_profitability.

Database Fields Tab: CRITICAL FINAL FIX: Click Get fields. Manually verify that the column names in the Table field column exactly match the names in the Stream field column (e.g., ensure Source_System in the table maps to the renamed field from Step 18).