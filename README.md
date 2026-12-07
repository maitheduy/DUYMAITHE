# Bản đồ 3D công trình Mai Thế Duy · S.S DUYMT

Mở `index.html` trong trình duyệt hiện đại. Tệp chạy độc lập, dùng được ngoại tuyến và không cần API key. Để dùng cho GitHub Pages, đặt tệp ở thư mục mà Pages đang xuất bản.

## Khám phá công trình

- Kéo bản đồ để xoay, cuộn để thu phóng. Bật **Di chuyển bản đồ** hoặc giữ Shift khi kéo để dời cả cụm. **Đặt lại góc nhìn** đưa góc xoay, mức thu phóng và vị trí về ban đầu.
- Kéo dải phân cách để đổi độ rộng hai khung. Trên màn hình hẹp, kéo dải theo chiều dọc để chỉnh chiều cao bản đồ. Có thể dùng các phím mũi tên khi dải phân cách có tiêu điểm.
- Chọn một nút hoặc nhan đề ở danh sách cuối trang để xem tác giả, DOI, mô tả và các liên kết đến nguồn.
- Tìm bằng nhan đề, từ khóa, DOI, tác giả hoặc nền tảng. Có thể kết hợp bộ lọc chủ đề, nguồn và loại tư liệu.
- Màu nút theo chủ đề chính. Bộ lọc nhận mọi nhãn khớp với nhan đề và từ khóa. Tóm tắt giúp xếp hạng các nhãn. Các nhãn là kết quả phân loại tự động và có thể cần hiệu chỉnh.
- Mũi tên liền theo chiều khai báo quan hệ trong metadata. Chiều mũi tên cần đọc cùng tên quan hệ, chẳng hạn `isCitedBy` và `references`. Nét đứt biểu thị gần chủ đề theo văn bản.
- **Xuất CSV** lưu các nút đang hiện, URL nguồn, chủ đề và quan hệ.

Trong bộ lọc nguồn, **ResearchGate** gom các công trình từ ResearchGate, Academia.edu, Griffith Research Online, Handle, Springer, Springer Proceedings, TU Graz, arXiv và ĐH Greifswald. Chi tiết từng công trình hiển thị tên nguồn và liên kết gốc.

## Phạm vi dữ liệu

Bản lưu ngày 07/12/2026 gồm 215 bản ghi công khai được Zenodo trả về theo [ORCID 0009-0009-8735-6264](https://orcid.org/0009-0009-8735-6264), cùng bảy tài liệu ngoài Zenodo. App kiểm tra ORCID trong danh sách tác giả và gộp phiên bản theo mã công trình.

## Thêm hoặc sửa liên kết

Chọn một công trình rồi bấm **Thay đổi và cập nhật liên kết**. Chọn chiều **Công trình trước đó → Công trình đang chọn** hoặc **Công trình đang chọn → Công trình kế tiếp**. Nhập nhan đề và DOI của công trình ở đầu còn lại vào hai ô riêng, rồi chọn hoặc tạo chủ đề. DOI đã có sẽ dùng lại nút tương ứng. Chọn một liên kết tự tạo trong hộp thoại để chỉnh sửa.

Các thay đổi được lưu trong trình duyệt đang dùng.

arXiv và Academia.edu cùng dẫn tới *The R-IFSs and their attractors*. PDF Griffith là bài về dạy phép chia phân số lớp 4. Bài ResearchGate về học sinh lớp 8–9 là một công trình khác. Slide TU Graz được ghi là trình bày của Christoph Bandt có cộng tác với Mathias Mesing và Mai Thế Duy.

Nhan đề luận án Greifswald được đối chiếu qua [trích dẫn học thuật](https://csdlkhoahoc.hueuni.edu.vn/data/2022/12/sajs_vol2_no2-2013.pdf#page=25). Địa chỉ kho do người dùng cung cấp yêu cầu xác minh trình duyệt khi kiểm tra.

Phạm vi Zenodo gồm các bản ghi công khai gắn ORCID này trong trường tác giả. Công trình đăng thiếu ORCID có thể nằm ngoài kết quả.

Khi chọn một nút, danh sách cuối trang hiện nút đang chọn và những nút sáng có liên kết trực tiếp. Kéo dải ngang trong khung chi tiết để chỉnh chiều cao phần tóm tắt và danh sách liên quan. Danh sách liên quan có vùng cuộn riêng, với tối đa bốn mục trong khung mặc định.

## Bản ZIP

Bản đóng gói từ GitHub Pages tại commit `0f166d5`, có nút đổi ba nhãn ngẫu nhiên và nút đang chọn màu đỏ đậm. Tệp `icon.webp` là ảnh đại diện vuông đi kèm và được dùng làm biểu tượng tab. Giải nén toàn bộ rồi mở `index.html`.
