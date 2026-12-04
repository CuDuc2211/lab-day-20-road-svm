# Lab Ngày 20 · Mẫu mục 7

Đây là bộ khung theo `Lab_Day_20.html`, mục 7, đối chiếu Task 1–7. **Không phải bài nộp đã hoàn thành.** Ô trống, dấu `[…]` và ID điền sẵn chỉ là chỗ điền; không phải dữ liệu, số đo hay kết quả của nhóm.

1. Data lead điền `sources.csv` cho từng video thật trước khi nhập CVAT. Một video chỉ lấy một đoạn 4 giây. Đánh `yes` đúng hai overlap clip do nhóm chọn (ít nhất một giao lộ có đèn và một đoạn vạch mờ/bị che). Theo đề: 20 JPG/clip, rộng 1280 px, thứ tự chuẩn; ví dụ `frames/c01/tennhom_c01_001.jpg`. Thay `contact_sheet.jpg` bằng ảnh ghép từ dữ liệu thật, không giữ khung trống.
2. Guideline owner sửa `ban_chinh_sua/guideline_v0.md`, xuất đè PDF mẫu. Sau khi coach duyệt form, sửa `guideline_v1.md`, cập nhật `changelog.md` và xuất PDF v1. `ban_chinh_sua/` phục vụ biên tập, không bắt buộc nộp.
3. Nhập kết quả thử model vào `prelabel_report.md`. Thêm XML thật từ CVAT for video 1.1 vào `cvat_export/`: mỗi clip riêng một file; mỗi overlap clip có bản riêng của từng annotator và thêm một bản team-gold. Không nộp các file `README.md` giữ chỗ trong hai thư mục dữ liệu.
4. Điền `iaa_report.md` cho cùng hai overlap clip ở v0 và v1. Ghi ≥5 ca thật trong `edge_cases.csv`. Dùng `ban_chinh_sua/form_de_xuat.csv` để soạn ≥3 đề xuất, gửi qua Google Form của lớp rồi ghi mã thật và trạng thái vào `form_ids.md`. Không tự điền duyệt thay coach.
5. Reviewer kiểm ≥60 nhãn thật từ clip riêng, so overlap với team-gold và kiểm QCD-25/26/27 cho toàn bộ lô; ghi `qc2_sheet.csv`. Điền `decision.md` đúng 5 dòng và dùng số liệu đã kiểm. Trong CSV, `pham_vi=nhan` là nhãn thuộc mẫu; `pham_vi=du_lieu` không cộng vào mẫu 60; `pham_vi=overlap` ghi kiểm tra team-gold. Nếu một nhãn có nhiều lỗi, có thể dùng nhiều dòng chung `mau_id`, nhưng chỉ đếm một lần khi tính số nhãn đã kiểm hoặc số nhãn có lỗi chính.
6. Sửa `ban_chinh_sua/present.pptx`, xuất thay `present.pdf` (5 slide). Làm mờ biển số, mặt người và che GPS trên ảnh đưa vào slide/form/bảng chung. Chỉ đưa sản phẩm thật lên Drive lớp; không gửi video gốc qua email, không đăng công khai.

## Điền nguồn nhanh
- `source_type`: `tu_quay`, `dashcam_nguoi_than`, hoặc `creative_commons`.
- `url_or_owner`: URL hoặc tên viết tắt người quay/chủ xe. `licence_or_consent`: chỉ ghi quyền đã xác minh, không dùng lời mẫu như bằng chứng.
- `start_time` dạng `hh:mm:ss`. `scene` ghi loại cảnh, `conditions` ghi ngày/đêm/mưa; `note` ghi lỗi nguồn, cảnh chói, vùng không gán hoặc giới hạn khác.

## Quy tắc quyết định (xét theo thứ tự)
1. Dưới 60 nhãn → kiểm thêm.
2. Có lỗi nặng → Rework; ngoại lệ QCD-25 do thiếu thông tin nguồn → Hold; nguồn không được phép → loại clip.
3. Lỗi chính >5% số nhãn kiểm → Rework.
4. Còn ca chưa rõ đang chờ coach duyệt → Hold.
5. Còn lại → Release trong phạm vi lớp.
