# Business Forecasting Case Studies

**Six forecasting problems from a business forecasting course: product adoption, hotel demand, inventory planning, production planning and stock prices.**

Coursework (individual and group). Built in Excel with written reports.

---

## Cases

| Case | Question | Method | Files |
|---|---|---|---|
| **E-book adoption** | How fast would U.S. consumers adopt e-books from 2002 to 2007? | Bass diffusion model (market size 40 million, innovation p = 0.03, imitation q = 0.38) | `E-Book_Adoption_Forecast_Report.docx` |
| **Marriott hotel rooms** | How many rooms will be occupied each day next week, and should the hotel accept a 60-room tour booking? | Compared simple average, seasonal naive, exponential smoothing (alpha 0.25 and 0.9999) and seasonally adjusted trend; recommended multiple regression | `Marriot Rooms Forecasting.xlsx`, `Marriot Rooms - Group 9.pdf` |
| **Chinese Pharmaceuticals** | How should a herbal-medicine maker with a 90 to 100 day lead time forecast demand and plan inventory? | Exponential smoothing with the alpha chosen by lowest MAE, MSE and MAPE; supply chain strengths and weaknesses | `Chinese Pharmaceuticals.docx`, `Chinese Pharma Dataset.xlsx` |
| **Aggregate planning** | Chase plan or level plan? | Chase vs. level production plan comparison | `Chase Plan and Level Plan Dataset.xlsx` |
| **Cambridge case** | Forecasts for student, commercial and industrial segments | Segment-level forecasting | `Cambridge Case Study.xlsx` |
| **S&P 500** | Patterns in historical index prices | Time-series analysis | `SP500_Data_Analysis.xlsx` |

## Key takeaways

- **E-books:** the Bass model gives annual and cumulative adopters for each year from 2002 to 2007; the main uncertainty is market size and how well analog-product parameters fit e-books.
- **Marriott:** multiple regression beat the simpler methods for weekly room forecasts.
- **Chinese Pharmaceuticals:** with a 90 to 100 day lead time, ad hoc reorder rules (about 1.5 months of supply) caused stockouts. Recommended seasonal indices for Chinese New Year, error-based alpha selection, and forecast-driven safety stock.

## Skills

Bass diffusion model · Exponential smoothing · Multiple regression · Forecast error metrics (MAE, MSE, MAPE) · Aggregate planning · Excel
