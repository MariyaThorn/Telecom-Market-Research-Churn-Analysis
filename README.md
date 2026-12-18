# Data

## Source
The dataset comes from **Company A**, an anonymous telecommunications service provider. It contains historical customer information across two linked tables.

| File | Rows | Columns | Content |
|---|---|---|---|
| `Client.csv` | 100,000 | 50 | Customer information |
| `Record.csv` | 100,000 | 51 | Customer information, including the churn target |

The tables are joined one to one on `Customer_ID`, giving 100,000 customers and about 100 columns.

## Target
`churn` (1 = left, 0 = stayed). About 49.6% of customers churned, so the sample is **balanced** and does not represent the real churn rate.

## Notes for use
- The company is anonymous, so the data cannot be linked to a real organisation or its real churn rate.
- Telecom data is used as a stand-in for digital banking. Findings describe these telecom customers.
- Some columns contain missing values and impossible negative values. The notebook documents how each is handled.
- The notebook excludes ethnicity, marital status, children and foreign travel from the model.

## Where to get it
Source URL: [add the link or reference here]
Licence: [add the licence or terms of use here]

The raw files are **not** included in this repository. Download them from the source above and place them in the folder set as `DATA_DIR` in the notebook.
