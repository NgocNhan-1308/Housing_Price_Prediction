# Dự đoán giá nhà Melbourne

Dự án học máy phân tích dữ liệu nhà ở Melbourne và xây dựng các mô hình hồi quy để dự đoán giá bán bất động sản. Dự án bao gồm khám phá dữ liệu, tiền xử lý, so sánh mô hình và diễn giải kết quả.

## Thông tin dự án

- **Môn học:** Machine Learning
- **Nhóm:** 7
- **Thành viên:**
  - Lê Ngọc Nhân — 25TX810016
  - Hồ Nhựt Nguyên — 25TX810015
  - Phan Đặng Ngọc Trân — 25TX810028
- **Bài toán:** Hồi quy có giám sát
- **Biến mục tiêu:** `Price` (AUD)
- **Dữ liệu:** Melbourne Housing Market, giai đoạn 2016–2018

## Kết quả nổi bật

Random Forest đạt kết quả tốt nhất trong các mô hình được so sánh, với RMSE trên tập kiểm tra khoảng **318,745 AUD** và R² **0.7725**. Các chỉ số bên dưới được lấy từ [`model_comparison.csv`](model_comparison.csv); RMSE và MAE được tính theo AUD.

| Mô hình | Train RMSE | CV RMSE | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|---:|---:|
| Random Forest | 148,527.25 | 306,403.07 | 318,744.88 | 172,065.72 | 0.7725 |
| Gradient Boosting | 291,903.63 | 317,446.51 | 335,140.74 | 193,156.89 | 0.7485 |
| Decision Tree | 270,005.05 | 370,472.27 | 387,304.23 | 214,024.81 | 0.6641 |
| Ridge Regression | 371,491.30 | 394,835.75 | 401,729.02 | 244,991.75 | 0.6386 |
| Linear Regression | 371,364.75 | 398,503.65 | 402,620.32 | 245,566.34 | 0.6370 |
| Dummy Regressor | 642,577.38 | 642,328.85 | 668,255.58 | 461,965.39 | ≈ 0 |

## Dữ liệu

Tập dữ liệu [`data/Melbourne_housing.csv`](data/Melbourne_housing.csv) có **34,857 dòng và 21 cột** trước khi làm sạch; 27,247 dòng có giá bán hợp lệ. Dữ liệu gồm giá bán, vị trí, loại bất động sản, số phòng, diện tích và các thuộc tính liên quan. Xem [`data/README.md`](data/README.md) để biết nguồn và mô tả chi tiết các biến.

## Quy trình và phương pháp

Quy trình phân tích trong notebook chính:

1. Kiểm tra cấu trúc dữ liệu, giá trị thiếu, dữ liệu trùng lặp và ngoại lệ.
2. Loại bỏ bản ghi thiếu `Price`, dòng trùng lặp và xử lý các giá trị bất thường.
3. Loại bỏ `Address`; trích xuất năm và tháng giao dịch từ `Date`.
4. Chia dữ liệu thành tập huấn luyện và kiểm tra theo tỷ lệ 80:20 (`random_state=42`).
5. Dùng `ColumnTransformer` và `Pipeline` để tiền xử lý:
   - Biến số: điền thiếu bằng trung vị và chuẩn hóa bằng `StandardScaler`.
   - Biến phân loại: điền thiếu bằng giá trị phổ biến và mã hóa one-hot; bỏ qua nhãn chưa gặp khi dự đoán.
6. Huấn luyện và so sánh Dummy, Linear Regression, Ridge, Decision Tree, Random Forest và Gradient Boosting.
7. Đánh giá bằng 5-fold cross-validation và tập kiểm tra; phân tích permutation importance và sai số dự đoán.

Các bước học tham số điền thiếu và mã hóa được đặt trong pipeline, fit trên tập huấn luyện để hạn chế rò rỉ dữ liệu.

## Cấu trúc repository

```text
.
├── code/
│   └── HousingPrice_Analysis.ipynb  # Notebook phân tích chính
├── data/
│   ├── Melbourne_housing.csv        # Dữ liệu
│   └── README.md                    # Nguồn và mô tả biến
├── image/                           # Biểu đồ phân tích và kết quả
├── Milestone.ipynb                  # Báo cáo tiến độ
├── Milestone.html
├── Report.ipynb                     # Báo cáo cuối kỳ
├── Report.html
├── Presentation.ipynb               # Nội dung thuyết trình
├── Presentation.html
├── Presentation.pptx                # Slide thuyết trình
├── Proposal.docx
└── model_comparison.csv              # Kết quả so sánh mô hình
```

## Cài đặt và chạy

Khuyến nghị Python 3.10 trở lên. Tạo môi trường ảo và cài các thư viện cần thiết:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter notebook pandas numpy matplotlib seaborn scikit-learn
```

Mở repository trong VS Code, chọn môi trường Python vừa tạo, mở `code/HousingPrice_Analysis.ipynb` và chạy các cell. Có thể chạy bằng Jupyter:

```powershell
jupyter notebook
```

## Độ đo đánh giá

- **RMSE:** căn bậc hai sai số bình phương trung bình; phạt mạnh các sai số lớn.
- **MAE:** sai số tuyệt đối trung bình.
- **R²:** tỷ lệ biến thiên của giá bán được mô hình giải thích.

## Hướng phát triển

- Thử biến đổi log cho biến mục tiêu và đánh giá lại trên thang AUD.
- Tinh chỉnh Random Forest và Gradient Boosting.
- Tạo thêm đặc trưng như tuổi nhà và tỷ lệ diện tích xây dựng trên diện tích đất.
- Thử các mô hình tăng cường khác và phương pháp diễn giải như SHAP.
- Xây dựng ứng dụng dự đoán giá nhà.
