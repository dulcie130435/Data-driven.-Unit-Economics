# Data driven. Unit Economics

## Project overview
This repository contains a simple Unit Economics analysis for a company.  
It reproduces calculations for key metrics: CAC, ARPU, COGS, Gross Margin, LTV and LTV/CAC, using provided source data and a Jupyter Notebook.

## Files
- The datasets are in the shared folder on Google Drive:
`https://drive.google.com/drive/folders/1qhOW9Y2orRXuzbX-kXEmuJ7TMQiRs2Uv?usp=drive_link`
- `Unit_TechStream_Solutions.ipynb` - Jupyter Notebook with computation

## How to reproduce
1. Open the notebook in Google Colab:
   - Upload `Unit_TechStream_Solutions.ipynb` to Colab or open it from GitHub in Colab.
2. Ensure Python packages are available (Colab already has these):
   ```bash
   pip install pandas 

***

## III. Calculate Unit Economics for "TechStream Solutions"
### Extract
```
import pandas as pd

df_customers_lifespan_data = pd.read_excel('https://docs.google.com/spreadsheets/d/1by8tPHwOnq3uKYK2E7sA9VBUYoPM4p1Rnrm_Ss9cyHI/export?format=xlsx')
df_customers_lifespan_data.head()

df_daily_marketing_spending = pd.read_excel('https://docs.google.com/spreadsheets/d/1AZOIThOV4P-0eYDge53ZwumVkfkHoYPWxst3k3Bv87c/export?format=xlsx')
df_daily_marketing_spending.head()

df_monthly_expenses = pd.read_excel('https://docs.google.com/spreadsheets/d/10OGbaywwMIqKgnPGy8VDvpBVtjyqln47iYa2lFhI9Mw/export?format=xlsx')
df_monthly_expenses.head()

df_payroll = pd.read_excel('https://docs.google.com/spreadsheets/d/1c_WihqTZCQvNgxzmd-OwhR9i5diwtfxXVLyMn8R-Lp4/export?format=xlsx')
df_payroll.head()

df_receipts_history = pd.read_excel('https://docs.google.com/spreadsheets/d/1qayqML1zCKdmtzutkcy9LWvE6xFRm6TGBEVkHHJKIuE/export?format=xlsx')
df_receipts_history.head()
```
### Calculate

**Chi phí thu hút khách hàng (CAC)**

- Monthly Spendings 
- Salary
- Marketing
- Number of New Customers

`CAC = (monthly_spending + salary + marketing) / no_new_customer`

**Doanh thu trung bình trên mỗi khách hàng (ARPU)**

- Total revenue
- Number of customer

`ARPU = total_revenue / no_of_customer`

**Giá vốn hàng bán (COGS)**

- Purchase during the period
    - Server and Software licenses
    - Production Salary

`COGS = server_cost + software_cost + product_team_salary`

**Tỷ suất lợi nhuận gộp (Gross Margin)**

`gross_margin = (total_revenue - cogs)/total_revenue*100`

**Giá trị vòng đời khách hàng (LTV)**

- Customer lifespan

`LTV = ARPU * avg_lifespan_months * gross_margin/100`

**Tỷ lệ LTV/CAC**

`ltv_per_cac = ltv/CAC`

### Brief summary of results and conclusions

- CAC: 1,213.97 USD

- ARPU: 266.99 USD

- COGS: 20,264 USD

- Gross Margin: 75.60%

- LTV: 1,986.27 USD

- LTV/CAC Ratio: 1.64

## Conclusion and Recommendations

**Kết luận**

- Dựa trên kết quả phân tích các chỉ số kinh tế đơn vị (Unit Economics):

    - Chi phí thu hút khách hàng (CAC): 1,213.97 USD

    - Doanh thu trung bình trên mỗi khách hàng (ARPU): 266.99 USD

    - Giá vốn hàng bán (COGS): 20,264 USD

    - Tỷ suất lợi nhuận gộp (Gross Margin): 75.60%

    - Giá trị vòng đời khách hàng (LTV): 1,986.27 USD

    - Tỷ lệ LTV/CAC: 1.64

- Tỷ lệ LTV/CAC = 1.64 cho thấy trung bình mỗi khách hàng mang lại doanh thu gấp khoảng 1.6 lần chi phí bỏ ra để thu hút họ. Mặc dù đây là tín hiệu tích cực (lớn hơn 1), nhưng con số này vẫn thấp hơn mức lý tưởng khoảng 3:1, vốn được xem là tiêu chuẩn tốt cho các doanh nghiệp tăng trưởng bền vững.

Điều này cho thấy doanh nghiệp đang có lãi trên mỗi khách hàng, nhưng biên lợi nhuận chưa đủ cao.

**Khuyến nghị**

1. Giảm chi phí thu hút khách hàng (CAC):
Đánh giá lại các kênh marketing và loại bỏ những kênh hoạt động kém hiệu quả.
Tăng cường chiến lược marketing tự nhiên (organic) và giới thiệu (referral) để giảm chi phí quảng cáo.

2. Tăng giá trị vòng đời khách hàng (LTV):
Phát triển các chương trình giữ chân khách hàng như ưu đãi, chăm sóc cá nhân hóa hoặc chương trình khách hàng thân thiết.
Thu thập và phân tích phản hồi khách hàng để cải thiện trải nghiệm và giảm tỷ lệ rời bỏ.

3. Giám sát và tối ưu tỷ suất lợi nhuận gộp (Gross Margin):
Xem xét lại chi phí vận hành và giá vốn (COGS) để đảm bảo khả năng mở rộng bền vững.

4. Hướng tới tỷ lệ LTV/CAC > 3.0:
Tỷ lệ 3:1 thường được xem là mức tối ưu cho doanh nghiệp có lợi nhuận bền vững. Để đạt được điều đó, doanh nghiệp cần tăng LTV khoảng 80% hoặc giảm CAC khoảng 45% — hoặc kết hợp cả hai hướng.

