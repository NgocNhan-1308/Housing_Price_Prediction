# Dự án Dự đoán Giá Nhà Melbourne

Dự án học máy sử dụng dữ liệu bất động sản Melbourne để phân tích, tiền xử lý dữ liệu và dự đoán giá bán nhà bằng các mô hình hồi quy.

## Thông tin nhóm

- **Môn học:** Machine Learning
- **Nhóm:** 7
- **Thành viên:**
  - Lê Ngọc Nhân - 25TX810016
  - Hồ Nhựt Nguyên - 25TX810015
  - Phan Đặng Ngọc Trân - 25TX810028

## Tổng quan bài toán

- **Loại bài toán:** Học có giám sát — Hồi quy
- **Biến mục tiêu:** `Price` (AUD)
- **Dữ liệu:** Melbourne Housing Market
- **Quy mô:** 34.857 dòng, 21 cột
- **Thời gian dữ liệu:** 2016–2018
- **Mục tiêu:** Dự đoán giá nhà dựa trên vị trí, diện tích, số phòng, loại nhà, năm xây dựng và các đặc trưng liên quan

## Cấu trúc project

```text
Housing_Price_Prediction/
├── README.md
├── Proposal.docx
├── Milestone.ipynb
├── Milestone.html
├── Report.ipynb
├── Report.html
├── Presentation.ipynb
├── Presentation.html
├── Presentation.pptx
├── model_comparison.csv
├── code/
│   └── HousingPrice_Analysis.ipynb
├── data/
│   ├── Melbourne_housing.csv
│   └── README.md
└── image/
    ├── 01_missing_values.png
    ├── 02_target_dist.png
    ├── 03_num_distributions.png
    ├── 04_corr_heatmap.png
    ├── 05_area_vs_price.png
    ├── 06_location_boxplot.png
    ├── actual_vs_predicted.png
    ├── correlation_heatmap.png
    ├── eda_relations.png
    ├── permutation_importance.png
    └── price_distribution.png
```

## Nội dung các tệp

| Tệp | Nội dung |
|---|---|
| `code/HousingPrice_Analysis.ipynb` | Notebook phân tích chính: nạp dữ liệu, làm sạch, EDA, tiền xử lý và huấn luyện mô hình |
| `Milestone.ipynb` | Báo cáo tiến độ giai đoạn Milestone |
| `Report.ipynb` | Báo cáo cuối kỳ, kết quả mô hình, tinh chỉnh, diễn giải và phân tích sai số |
| `Presentation.ipynb` | Nội dung trình bày dạng notebook |
| `Presentation.pptx` | Slide trình bày PowerPoint |
| `model_comparison.csv` | Bảng so sánh hiệu năng các mô hình |
| `data/Melbourne_housing.csv` | Tập dữ liệu gốc |
| `data/README.md` | Mô tả chi tiết các biến dữ liệu |

## Quy trình phân tích

1. Kiểm tra kích thước dữ liệu, kiểu dữ liệu, giá trị thiếu và dòng trùng lặp.
2. Loại bỏ dòng thiếu biến mục tiêu `Price`.
3. Loại bỏ dòng trùng lặp hoàn toàn.
4. Chuẩn hóa các giá trị bất thường của `YearBuilt` và `BuildingArea`.
5. Loại bỏ cột định danh `Address`.
6. Trích xuất `SaleYear` và `SaleMonth` từ cột `Date`.
7. Chia dữ liệu theo tỷ lệ 80% train và 20% test, `random_state=42`.
8. Xây dựng Pipeline tiền xử lý và huấn luyện mô hình.
9. Đánh giá mô hình bằng 5-fold Cross-Validation và tập test.
10. Phân tích permutation importance và sai số dự đoán.

Toàn bộ bước thống kê và điền giá trị thiếu được thực hiện sau khi chia dữ liệu để tránh rò rỉ dữ liệu.

## Pipeline tiền xử lý

### Biến số

- `SimpleImputer(strategy="median")`
- `StandardScaler()`

### Biến phân loại

- `SimpleImputer(strategy="most_frequent")`
- `OneHotEncoder(handle_unknown="ignore", min_frequency=10)`

Các biến số và phân loại được kết hợp bằng `ColumnTransformer`.

## Các mô hình

- Dummy Regressor
- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## Độ đo đánh giá

- **RMSE:** Root Mean Squared Error
- **MAE:** Mean Absolute Error
- **R²:** Tỷ lệ phương sai được mô hình giải thích

## Kết quả thực nghiệm

Các kết quả được lưu trong `model_comparison.csv`.

| Mô hình | Train RMSE | CV RMSE | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|---:|---:|
| Random Forest | 148.527 | 306.403 | 318.745 | 172.066 | 0.7725 |
| Gradient Boosting | 291.904 | 317.447 | 335.141 | 193.157 | 0.7485 |
| Decision Tree | 270.005 | 370.472 | 387.304 | 214.025 | 0.6641 |
| Ridge | 371.491 | 394.836 | 401.729 | 244.992 | 0.6386 |
| Linear Regression | 371.365 | 398.504 | 402.620 | 245.566 | 0.6370 |
| Dummy | 642.577 | 642.329 | 668.256 | 461.965 | ≈ 0 |

Random Forest có hiệu năng tốt nhất trong các mô hình được so sánh. Gradient Boosting xếp thứ hai.

## Phân tích và diễn giải

Project sử dụng Permutation Importance để đánh giá mức độ ảnh hưởng của từng đặc trưng. Các yếu tố quan trọng có thể gồm:

- Khoảng cách đến trung tâm Melbourne
- Diện tích xây dựng và diện tích đất
- Số phòng và số phòng ngủ
- Loại bất động sản
- Vùng địa lý

Các hình phân tích nằm trong thư mục `image`, bao gồm phân phối dữ liệu, ma trận tương quan, quan hệ giữa vị trí và giá, permutation importance và phân tích giá thực tế so với giá dự đoán.

## Cài đặt môi trường

Khuyến nghị sử dụng Python 3.10 trở lên.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter notebook pandas numpy matplotlib seaborn scikit-learn
```

## Chạy project

### Trong VS Code

1. Mở thư mục project trong VS Code.
2. Cài Python và Jupyter extension.
3. Chọn môi trường Python tương ứng.
4. Mở `code/HousingPrice_Analysis.ipynb`.
5. Chọn **Run All**.

### Bằng Jupyter Notebook

```powershell
jupyter notebook
```

Sau đó mở notebook trong thư mục `code`.

### Chạy notebook bằng dòng lệnh

```powershell
jupyter nbconvert --to notebook --execute code/HousingPrice_Analysis.ipynb --ExecutePreprocessor.timeout=600
```

## Hướng phát triển

- Kiểm thử biến đổi logarithm cho biến mục tiêu
- Tinh chỉnh Random Forest và Gradient Boosting bằng GridSearch hoặc RandomizedSearch
- Tạo thêm đặc trưng về tuổi nhà và tỷ lệ diện tích xây dựng trên diện tích đất
- Thử XGBoost hoặc LightGBM
- Sử dụng SHAP để diễn giải mô hình
- Xây dựng ứng dụng dự đoán bằng Streamlit
