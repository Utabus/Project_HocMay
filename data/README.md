# Tập dữ liệu: Credit Risk Dataset

## 1. Thông tin chung
- **Tên tập dữ liệu:** Credit Risk Dataset
- **Nguồn:** Kaggle — tác giả *laotse* ([https://www.kaggle.com/datasets/laotse/credit-risk-dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset))
- **Tệp dữ liệu:** `credit_risk_dataset.csv`
- **Mô tả nguồn gốc:** Theo mô tả trên Kaggle, đây là tập dữ liệu mô phỏng dữ liệu của cục thông tin tín dụng (credit bureau); nguồn gốc thu thập ban đầu không được công bố chi tiết.
- **Quy mô:** 32.581 quan sát (trước khi làm sạch) và 12 biến. Mỗi dòng tương ứng với một khoản vay của một người vay.
- **Bài toán:** Phân loại nhị phân dự đoán xác suất vỡ nợ (`loan_status = 1`), phục vụ bài toán tối ưu ngưỡng quyết định cho vay theo chi phí tổn thất kỳ vọng.

## 2. Mô tả các biến

| Tên biến | Mô tả | Loại dữ liệu | Ghi chú |
| :--- | :--- | :--- | :--- |
| `person_age` | Tuổi người vay | Số rời rạc | Có giá trị bất thường (> 100) cần loại bỏ |
| `person_income` | Thu nhập hằng năm | Số liên tục | Phân phối lệch phải |
| `person_home_ownership` | Tình trạng nhà ở (`RENT`, `OWN`, `MORTGAGE`, `OTHER`) | Phân loại | 4 nhóm |
| `person_emp_length` | Số năm làm việc | Số rời rạc | Có giá trị thiếu và giá trị bất thường (> 60) |
| `loan_intent` | Mục đích vay (`EDUCATION`, `MEDICAL`, `VENTURE`, `PERSONAL`, `DEBTCONSOLIDATION`, `HOMEIMPROVEMENT`) | Phân loại | 6 nhóm |
| `loan_grade` | Hạng khoản vay (`A`–`G`) do bên cho vay xếp | Phân loại (thứ bậc) | Chỉ có sau khi bên cho vay thẩm định |
| `loan_amnt` | Số tiền vay | Số liên tục | — |
| `loan_int_rate` | Lãi suất khoản vay (%) | Số liên tục | Có giá trị thiếu; chỉ có sau khi định giá |
| `loan_percent_income` | Tỷ lệ số tiền vay trên thu nhập | Số liên tục | Yếu tố rủi ro quan trọng |
| `cb_person_default_on_file` | Từng vỡ nợ trong lịch sử tín dụng (`Y`/`N`) | Phân loại (nhị phân) | — |
| `cb_person_cred_hist_length` | Độ dài lịch sử tín dụng (năm) | Số rời rạc | — |
| `loan_status` | Trạng thái khoản vay (`1` = vỡ nợ, `0` = không vỡ nợ) | Phân loại (nhị phân) | **Biến mục tiêu** (~22% vỡ nợ, mất cân bằng nhãn) |

## 3. Đặc điểm và lưu ý tiền xử lý
- **Mất cân bằng nhãn:** Tỷ lệ vỡ nợ (`loan_status = 1`) chiếm khoảng 22%.
- **Dòng trùng lặp:** Có một số dòng trùng lặp hoàn toàn, được loại bỏ trước khi chia tập train/test.
- **Giá trị bất thường (outliers):** Có một số quan sát `person_age > 100` và `person_emp_length > 60` (lỗi nhập liệu), được loại bỏ trong bước làm sạch.
- **Giá trị thiếu:** Hai biến `person_emp_length` và `loan_int_rate` có giá trị thiếu. Trong thực nghiệm, các giá trị thiếu được điền bằng trung vị của tập huấn luyện kèm biến đánh dấu thiếu (`MissingIndicator` / `add_indicator=True`) bên trong `Pipeline` để tránh rò rỉ dữ liệu.
- **Hai bộ biến thực nghiệm:**
  - **Bộ A (thông tin đầu vào ban đầu):** 9 biến (loại bỏ `loan_grade` và `loan_int_rate` vì chỉ có sau thẩm định).
  - **Bộ B (đầy đủ):** 11 biến (bao gồm cả `loan_grade` và `loan_int_rate`).
