## 1. Thông tin chung

- **Tên tập dữ liệu:** Melbourne Housing Market Dataset
- **Nguồn:** Kaggle — Melbourne Housing Market (dữ liệu giao dịch bất động sản tại Melbourne, Úc giai đoạn 01/2016 – 03/2018)
- **Tệp dữ liệu:** `Melbourne_housing.csv`
- **Mô tả nguồn gốc:** Dữ liệu được thu thập từ các phiên giao dịch và đấu giá nhà đất công khai tại Melbourne, bao gồm thông tin đặc điểm căn nhà, vị trí địa lý, khu vực hành chính và giá bán thực tế.
- **Quy mô:** 34.857 quan sát (trước khi làm sạch) và 21 biến (trong đó có 27.247 quan sát có giá bán hợp lệ). Mỗi dòng tương ứng với một bất động sản được rao bán/giao dịch.
- **Bài toán:** Hồi quy (Regression) dự đoán giá bán bất động sản (`Price`, đơn vị AUD), phục vụ định giá nhà và phân tích các yếu tố ảnh hưởng đến giá trị bất động sản.

## 2. Mô tả các biến

| Tên biến | Mô tả | Loại dữ liệu | Ghi chú |
| :--- | :--- | :--- | :--- |
| `Suburb` | Tên khu vực / vùng ngoại ô | Phân loại | 351 nhóm |
| `Address` | Địa chỉ cụ thể của bất động sản | Văn bản (định danh) | Loại bỏ trước khi huấn luyện |
| `Rooms` | Tổng số phòng | Số rời rạc | Không có giá trị thiếu |
| `Type` | Loại hình nhà (`h`: nhà phố/biệt thự, `u`: căn hộ, `t`: nhà liền kề) | Phân loại | 3 nhóm |
| `Price` | Giá bán bất động sản (AUD) | Số liên tục | **Biến mục tiêu** (thiếu 21.83%, phân phối lệch phải) |
| `Method` | Phương thức giao dịch (`S`, `SP`, `PI`, `VB`, `SN`, `PN`, `SA`, `W`, `SS`) | Phân loại | 9 nhóm |
| `SellerG` | Đơn vị / công ty môi giới bất động sản | Phân loại | 388 nhóm |
| `Date` | Ngày giao dịch (01/2016 – 03/2018) | Thời gian | Tách thành Năm / Tháng giao dịch |
| `Distance` | Khoảng cách từ căn nhà đến trung tâm Melbourne (km) | Số liên tục | Thiếu 1 dòng |
| `Postcode` | Mã bưu chính khu vực | Phân loại / Mã | 211 mã khu vực |
| `Bedroom2` | Số phòng ngủ (nguồn bổ sung) | Số rời rạc | Thiếu 23.57% |
| `Bathroom` | Số phòng tắm | Số rời rạc | Thiếu 23.60% |
| `Car` | Số chỗ đậu xe ô tô | Số rời rạc | Thiếu 25.04% |
| `Landsize` | Diện tích đất (m²) | Số liên tục | Thiếu 33.88%; có 2.437 dòng bằng 0 (chủ yếu là căn hộ) |
| `BuildingArea` | Diện tích sàn xây dựng (m²) | Số liên tục | Thiếu 60.58%; có 76 dòng bằng 0 |
| `YearBuilt` | Năm xây dựng căn nhà | Số rời rạc | Thiếu 55.39%; có lỗi nhập liệu (`1196`, `2106`) |
| `CouncilArea` | Hội đồng / cơ quan quản lý địa phương | Phân loại | 33 nhóm; thiếu 3 dòng |
| `Lattitude` | Vĩ độ địa lý | Số liên tục | Thiếu 22.88% |
| `Longtitude` | Kinh độ địa lý | Số liên tục | Thiếu 22.88% |
| `Regionname` | Tên vùng địa lý lớn tại Melbourne | Phân loại | 8 nhóm; thiếu 3 dòng |
| `Propertycount` | Tổng số bất động sản trong khu vực (`Suburb`) | Số rời rạc | Thiếu 3 dòng |

## 3. Đặc điểm và lưu ý tiền xử lý

- **Thiếu biến mục tiêu:** Có 7.610 quan sát (`21.83%`) không có giá trị `Price`, bắt buộc loại bỏ trước khi chia tập train/test (còn lại 27.247 quan sát hợp lệ).
- **Phân phối lệch phải:** Biến `Price` có độ lệch phải rõ rệt (`Skewness = 2.59`, trung vị 870.000 AUD, tối đa 11.200.000 AUD), phù hợp để kiểm chứng tác động của biến đổi log (`log1p(Price)`).
- **Dòng trùng lặp:** Có 1 dòng trùng lặp hoàn toàn, được loại bỏ trước khi chia tập train/test.
- **Giá trị bất thường (outliers):** Xuất hiện lỗi nhập liệu ở `YearBuilt` (`1196` và `2106`), cùng các giá trị bằng `0` ở `BuildingArea` (76 dòng) cần được chuyển về `NaN` hoặc loại bỏ trong bước làm sạch sơ bộ.
- **Giá trị thiếu:** Nhiều biến quan trọng như `BuildingArea` (60.58%), `YearBuilt` (55.39%), `Landsize` (33.88%) bị thiếu đáng kể. Trong thực nghiệm, toàn bộ bước điền giá trị thiếu (`SimpleImputer` bằng trung vị/mode) được đặt bên trong `Pipeline` sau khi chia tập train/test để tránh rò rỉ dữ liệu (*Data Leakage*).
- **Xử lý đặc trưng:** Loại bỏ cột định danh `Address`; trích xuất `SaleYear`, `SaleMonth` từ cột `Date`; nhóm các giá trị hiếm ở biến phân loại nhiều nhãn (`Suburb`, `SellerG`) nếu cần khi mã hóa `OneHotEncoder`.