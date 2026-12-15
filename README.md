# Housing Price Prediction - Melbourne

Dự án Học máy dự đoán giá bán bất động sản tại Melbourne, Úc bằng các mô hình hồi quy. Dự án bao gồm xử lý dữ liệu, phân tích khám phá, xây dựng Pipeline tiền xử lý, huấn luyện mô hình, đánh giá kết quả, diễn giải mô hình và phân tích sai số.

## Thông tin nhóm

- **Môn học:** Machine Learning
- **Nhóm:** 7
- **Thành viên:**
  - Lê Ngọc Nhân - 25TX810016
  - Hồ Nhựt Nguyên - 25TX810015
  - Phan Đặng Ngọc Trân - 25TX810028

## Tổng quan bài toán

- **Loại bài toán:** Học có giám sát - Hồi quy
- **Biến mục tiêu:** `Price`, đơn vị là AUD
- **Dữ liệu:** Melbourne Housing Market
- **Quy mô:** 34.857 dòng và 21 cột
- **Khoảng thời gian:** 2016-2018
- **Mục tiêu:** Dự đoán giá nhà từ vị trí, diện tích, số phòng, loại nhà, năm xây dựng và các đặc trưng liên quan

Các câu hỏi nghiên cứu chính:

1. Mô hình nào dự đoán giá nhà chính xác nhất?
2. Yếu tố nào ảnh hưởng mạnh nhất đến giá nhà?
3. Biến đổi logarithm có cải thiện hiệu năng của mô hình không?
4. Mô hình dự đoán sai nhiều nhất ở phân khúc giá nào?
5. Pipeline tiền xử lý và tinh chỉnh siêu tham số ảnh hưởng thế nào đến khả năng tổng quát hóa?

## Cấu trúc project

```text
New folder/
├── README.md
├── Proposal.docx
├── Milestone.ipynb
├── Report.ipynb
├── Presentation.ipynb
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

## Nội dung các notebook

| Tệp | Nội dung |
|---|---|
| `code/HousingPrice_Analysis.ipynb` | Notebook phân tích chính: setup, nạp dữ liệu, làm sạch, EDA, Pipeline và baseline |
| `Milestone.ipynb` | Báo cáo tiến độ giai đoạn Milestone |
| `Report.ipynb` | Báo cáo cuối kỳ, huấn luyện mô hình, tinh chỉnh, diễn giải và phân tích sai số |
| `Presentation.ipynb` | Nội dung trình bày bài dự án |

## Dữ liệu

Tập dữ liệu gốc nằm tại `data/Melbourne_housing.csv`, gồm các nhóm thông tin:

- **Vị trí:** `Suburb`, `Address`, `Distance`, `Postcode`, `CouncilArea`, `Regionname`
- **Thông tin bất động sản:** `Rooms`, `Bedroom2`, `Bathroom`, `Car`, `Type`
- **Diện tích và năm xây dựng:** `Landsize`, `BuildingArea`, `YearBuilt`
- **Giao dịch:** `Method`, `SellerG`, `Date`
- **Vị trí địa lý:** `Lattitude`, `Longtitude`
- **Mật độ khu vực:** `Propertycount`
- **Biến mục tiêu:** `Price`

Mô tả chi tiết từng cột được lưu trong `data/README.md`.

## Quy trình tiền xử lý

1. Kiểm tra kích thước, kiểu dữ liệu, giá trị thiếu và dòng trùng lặp.
2. Loại bỏ dòng thiếu hoặc không hợp lệ ở biến mục tiêu `Price`.
3. Loại bỏ dòng trùng lặp hoàn toàn.
4. Chuyển giá trị bất thường của `YearBuilt` và `BuildingArea` thành `NaN`.
5. Loại bỏ cột định danh `Address`.
6. Trích xuất `SaleYear` và `SaleMonth` từ cột `Date`.
7. Chia dữ liệu 80% train và 20% test với `random_state=42`.
8. Xây dựng Pipeline để điền thiếu, mã hóa và chuẩn hóa dữ liệu.
9. Huấn luyện mô hình trên tập train bằng 5-fold Cross-Validation.
10. Đánh giá mô hình trên tập test chưa tham gia huấn luyện.

Toàn bộ bước thống kê và điền thiếu được fit sau khi chia train/test để hạn chế rò rỉ dữ liệu.

## Pipeline tiền xử lý

### Biến số

- `SimpleImputer(strategy="median")`
- `StandardScaler()`

### Biến phân loại

- `SimpleImputer(strategy="most_frequent")`
- `OneHotEncoder(handle_unknown="ignore", min_frequency=10)`

Các biến số và phân loại được kết hợp bằng `ColumnTransformer`.

## Các mô hình

- Dummy Regressor - mô hình baseline
- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

Các độ đo sử dụng:

- **RMSE:** Sai số bình phương trung bình căn
- **MAE:** Sai số tuyệt đối trung bình
- **R²:** Tỷ lệ phương sai được mô hình giải thích

## Kết quả thực nghiệm

Kết quả được lưu trong `model_comparison.csv`:

| Mô hình | Train RMSE | CV RMSE | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|---:|---:|
| Random Forest | 148.527 | 306.403 | 318.745 | 172.066 | 0.7725 |
| Gradient Boosting | 291.904 | 317.447 | 335.141 | 193.157 | 0.7485 |
| Decision Tree | 270.005 | 370.472 | 387.304 | 214.025 | 0.6641 |
| Ridge | 371.491 | 394.836 | 401.729 | 244.992 | 0.6386 |
| Linear Regression | 371.365 | 398.504 | 402.620 | 245.566 | 0.6370 |
| Dummy | 642.577 | 642.329 | 668.256 | 461.965 | ≈ 0 |

Theo bảng kết quả hiện có:

- Random Forest đạt RMSE, MAE và R² tốt nhất.
- Gradient Boosting xếp thứ hai.
- Ridge cải thiện đáng kể so với Linear Regression nhờ regularization L2.
- Dummy Regressor làm mốc tham chiếu tối thiểu.

Các số liệu trên phản ánh kết quả hiện được ghi trong `model_comparison.csv`. Nếu notebook được chạy lại trong môi trường khác, kết quả có thể thay đổi tùy phiên bản thư viện và cấu hình phần cứng.

## Phân tích chính

### Phân phối dữ liệu

Biến `Price` có phân phối lệch phải mạnh do ảnh hưởng của các căn nhà có giá cao. Biến đổi `log1p(Price)` làm phân phối cân bằng hơn và phù hợp để thử nghiệm mô hình trên thang logarithm.

### EDA

Các biểu đồ nằm trong thư mục `image` phân tích:

- Tỷ lệ dữ liệu thiếu
- Phân phối `Price` trước và sau biến đổi logarithm
- Phân phối biến số
- Ma trận tương quan
- Quan hệ giữa vị trí, loại nhà, số phòng và giá bán
- Giá theo vùng địa lý

### Diễn giải mô hình

Project sử dụng `Permutation Importance` trên tập test để đánh giá mức độ đóng góp của từng đặc trưng. Các yếu tố có khả năng ảnh hưởng mạnh gồm:

- Khoảng cách tới trung tâm Melbourne
- Diện tích xây dựng và diện tích đất
- Số phòng và số phòng ngủ
- Loại bất động sản
- Vùng địa lý

### Phân tích sai số

Các sai số được phân tích bằng:

- Biểu đồ giá thực tế so với giá dự đoán
- Residual plot
- Top 10 mẫu có sai số tuyệt đối lớn nhất
- Sai số theo phân khúc giá thấp, trung cấp và cao cấp

Phân khúc nhà giá cao thường khó dự đoán hơn do ít mẫu và xuất hiện nhiều biến ngoại lai.

## Cài đặt môi trường

Khuyến nghị Python 3.10 trở lên.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter notebook pandas numpy matplotlib seaborn scikit-learn
```

Nếu `python` không hoạt động trong PowerShell, chọn Python interpreter có sẵn trong VS Code trước khi chạy notebook.

## Chạy project

### Chạy trong VS Code

1. Mở thư mục project trong VS Code.
2. Cài extension Python và Jupyter.
3. Chọn Python interpreter.
4. Mở `code/HousingPrice_Analysis.ipynb`.
5. Chọn `Run All`.

### Chạy bằng Jupyter Notebook

```powershell
jupyter notebook
```

Sau đó mở notebook trong thư mục `code`.

### Chạy bằng dòng lệnh

```powershell
jupyter nbconvert --to notebook --execute code/HousingPrice_Analysis.ipynb --ExecutePreprocessor.timeout=600
```

## Các thư viện chính

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- seaborn
- scikit-learn

## Trạng thái tài liệu

- `Milestone.ipynb`: đã có phần báo cáo tiến độ và kết quả thực hiện tại milestone
- `Report.ipynb`: là báo cáo cuối kỳ; các phần hoàn thiện cần được chạy lại để cập nhật kết quả mới nhất
- `Presentation.ipynb`: là slide trình bày ngắn của project
- `model_comparison.csv`: là nguồn số liệu mô hình hiện được lưu trong project

## Hướng phát triển

- Thử nghiệm biến đổi logarithm cho biến mục tiêu
- Thực hiện GridSearch hoặc RandomizedSearch cho Random Forest và Gradient Boosting
- Thêm feature engineering cho tuổi nhà, tỷ lệ diện tích xây dựng/đất và khoảng cách địa lý
- Thử các mô hình XGBoost hoặc LightGBM
- Sử dụng SHAP để diễn giải mô hình chi tiết hơn
- Xây dựng ứng dụng demo dự đoán bằng Streamlit
