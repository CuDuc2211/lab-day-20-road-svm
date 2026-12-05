# Guideline v0 — Gán nhãn phần tử đường

**Lab Ngày 20 · Đã chốt 4 lớp và quy tắc v0 · Chưa gán thử**

## 1. Phạm vi và 4 lớp đã chốt
Chọn `lane` và `drivable` để phân biệt cảnh có vạch với hẻm hoặc đường vạch mờ; chọn `traffic_light` và `traffic_sign` để bao phủ hai nhóm cảnh giao lộ và nhiều biển báo. Chỉ gán bốn lớp này; không gán người hay phương tiện.

| Lớp | Cách vẽ đề xuất | Thuộc tính và giá trị |
|---|---|---|
| `lane` — vạch làn | Polyline dọc giữa phần vạch nhìn thấy; không đoán nét vạch qua đoạn bị che. | `position`: L1, R1, L2, R2, other; `style`: solid, dashed; `color`: white, yellow, other; `kind`: single, double. |
| `drivable` — vùng xe chạy được | Polygon bám ranh giới vùng xe chạy được xác định trong ảnh; không lấn lên vỉa hè. | `area_type`: direct, alternative. |
| `traffic_light` — đèn giao thông | Box ôm cụm đèn nhìn thấy, không lấy cột hoặc tay đỡ. | `color`: red, yellow, green, off, unknown; `type`: vehicle, pedestrian, beacon. |
| `traffic_sign` — biển báo | Box ôm mặt từng biển nhận diện được, không lấy cột hoặc khung treo. | `group`: prohibitory, mandatory, warning, information, supplementary, other. |

## 2. Năm quy tắc theo thời gian
1. **Giữ ID:** Cùng một phần tử vật lý qua các frame thì giữ cùng ID; không đổi ID vì góc nhìn hay kích thước thay đổi. Rà các frame nội suy giữa hai keyframe.
2. **Bị che:** Còn thấy một phần và xác định được đối tượng thì giữ ID, đánh dấu `occluded`; không vẽ phần bị che theo phỏng đoán. Mất hẳn thì không để nội suy sinh hình giả.
3. **Kết thúc track:** Khi ra khỏi khung hoặc không còn đủ căn cứ để theo dõi, đánh `Outside` từ frame đầu không còn quan sát được; không xóa frame cuối còn thấy.
4. **Mở hoặc nối track:** Vật thể khác thì mở ID mới. Khi xuất hiện lại sau khoảng che, chỉ nối ID cũ nếu có căn cứ rõ; nếu không, mở ID mới và ghi ca khó.
5. **Đổi thuộc tính:** Đặt keyframe tại frame đầu xác nhận thay đổi thật, ví dụ đèn đổi màu. Nếu không xác định được màu thì dùng `unknown`; chỉ dùng `off` khi thấy rõ đèn không sáng.

## 3. Vùng không gán
Không gán chữ giờ, tốc độ, GPS in trên hình, nắp capo và vết bẩn trên kính. Không dùng các vùng này làm căn cứ kéo dài đường hoặc vùng chạy.

## 4. Ca khó cần kiểm khi gán thử
Kiểm vạch đứt so với vạch bị che, ranh giới `drivable` bị khuất, đèn khó đọc màu và biển mờ. Không đoán nhóm biển hoặc dùng `other` thay cho “không đọc được”. Sau khi xác minh nguồn, gán thử 3 frame và ghi các ca thật vào `edge_cases.csv`; chưa có kết quả gán thử.

*Căn cứ: Lab_Day_20.html, mục 3 và Task 1. Thuộc tính đối chiếu với cvat/labels.json trong repo Student của Lab Ngày 20.*
