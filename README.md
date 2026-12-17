# Dự đoán rủi ro tín dụng (Credit Risk Prediction)

Đồ án môn học **Machine Learning** — **Nhóm 1** (Trường ĐH Sư phạm Kỹ thuật TP.HCM - HCMUTE).

## Thành viên nhóm
| STT | Họ và tên |
| :---: | :--- |
| 1 | Trương Văn Giáp |
| 2 | Võ Hoàng Tùng |
| 3 | Nguyễn Chí Khang |
| 4 | Nguyễn Huy Toàn |

---

## 1. Giới thiệu bài toán
Khi xét duyệt một khoản vay, ngân hàng phải đánh đổi giữa hai loại sai lầm có chi phí rất khác nhau:
- **Cho vay nhầm người vỡ nợ (False Negative):** mất phần lớn số tiền cho vay (tính theo tỷ lệ tổn thất khi vỡ nợ `LGD = 0.6`).
- **Từ chối nhầm người trả nợ tốt (False Positive):** mất cơ hội thu tiền lãi và khách hàng.

Do đó, đồ án không chỉ dừng lại ở việc dự đoán xác suất vỡ nợ (`loan_status = 1`) mà còn giải quyết bài toán **tối ưu ngưỡng quyết định theo chi phí kỳ vọng**, kết hợp phân tích **định giá lãi suất hòa vốn**, **chiến lược duyệt danh mục**, **diễn giải mô hình**, **phân tích lỗi**, **calibration** và **công bằng theo nhóm tuổi**.

---

## 2. Cấu trúc thư mục

```text
DoAn_HocMay/
├── data/
│   ├── credit_risk_dataset.csv      # Tập dữ liệu gốc từ Kaggle (32.581 dòng, 12 biến)
│   └── README.md                    # Mô tả chi tiết tập dữ liệu và các biến
├── image/                           # 16 biểu đồ trích xuất từ thực nghiệm
├── code/
│   └── CreditRisk_Analysis.ipynb    # Notebook mã nguồn thực nghiệm & phân tích
├── Proposal.docx                    # Đề xuất đồ án
├── Milestone.ipynb                  # Báo cáo tiến độ (Mục 0–7)
├── Milestone.html                   # Bản xuất HTML của Milestone
├── Presentation.ipynb               # Slide thuyết trình đồ án
├── Presentation.html                # Bản xuất HTML của Presentation
├── Presentation.pptx                # Slide PowerPoint (12 slide, có ghi chú thuyết trình)
├── Presentation_Script.docx         # Kịch bản thuyết trình (~10 phút) và câu hỏi có thể gặp
├── Report.ipynb                     # Báo cáo hoàn chỉnh (Mục 0–15)
└── Report.html                      # Bản xuất HTML của Report
```

---

## 3. Dữ liệu & Phương pháp
- **Nguồn dữ liệu:** [Credit Risk Dataset (Kaggle – *laotse*)](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) gồm **32.581 quan sát** và **12 biến**, tỷ lệ vỡ nợ **21.82%**.
- **Làm sạch:** Loại **165 dòng trùng lặp**, **5 dòng** có `person_age > 100`, **2 dòng** có `person_emp_length > 60`.
- **Tiền xử lý chống rò rỉ dữ liệu:** Toàn bộ bước điền giá trị thiếu (`person_emp_length`, `loan_int_rate` bằng trung vị kèm biến đánh dấu thiếu), mã hóa biến phân loại và chuẩn hóa được đóng gói trong `Pipeline` của `scikit-learn`.
- **Thiết kế thực nghiệm:**
  - Chia Train/Test **80/20** có phân tầng (`Stratified`) theo `loan_status`, chọn siêu tham số và ngưỡng tối ưu bằng **5-fold Stratified CV** trên tập Train.
  - So sánh **Bộ A** (9 biến thông tin ban đầu) và **Bộ B** (11 biến, thêm `loan_grade` và `loan_int_rate` có sau thẩm định).
  - Các mô hình: `DummyClassifier`, `Logistic Regression`, `k-NN`, `Decision Tree`, `Random Forest`, `Gradient Boosting (HistGradientBoostingClassifier)`.

---

## 4. Kết quả chính

| Hạng mục | Kết quả thực nghiệm |
| :--- | :--- |
| **Mô hình tốt nhất (CV)** | **Gradient Boosting (HGB)** |
| **PR-AUC (5-fold CV)** | Bộ A: **0.8058** \| Bộ B: **0.8998** |
| **Ngưỡng tối ưu theo chi phí (`LGD = 0.6`)** | **0.16** (thay vì mặc định `0.50`) |
| **Tổng tổn thất trên tập Test** | Ngưỡng `0.5`: **3,428,303** → Ngưỡng `0.16`: **2,387,688** (**tiết kiệm 30.4%**) |
| **Định giá lãi suất** | **36.8%** (2,153 / 5,851) khoản vay bị định giá thấp; tỷ lệ vỡ nợ thực tế nhóm định giá thấp đạt **48.6%** so với **6.5%** ở nhóm định giá đủ |
| **Phân tích lỗi (tại ngưỡng `0.16`)** | Bỏ sót **244 / 1,418** người vỡ nợ (**17.2%**), chủ yếu là các hồ sơ có chỉ số tốt tương tự nhóm trả nợ đúng |
| **Công bằng theo tuổi (Bộ A)** | Bỏ `person_age` giữ PR-AUC CV gần như không đổi (**0.8058** → **0.8039**) |

---

## 5. Hướng dẫn chạy lại thực nghiệm

1. Cài đặt các thư viện cần thiết:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn kagglehub jupyter nbconvert
   ```
2. Chạy lại toàn bộ notebook thực nghiệm:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace code/CreditRisk_Analysis.ipynb
   ```
3. Xuất các tài liệu sang HTML:
   ```bash
   jupyter nbconvert --to html Milestone.ipynb
   jupyter nbconvert --to html Report.ipynb
   jupyter nbconvert --to html --embed-images Presentation.ipynb
   ```
