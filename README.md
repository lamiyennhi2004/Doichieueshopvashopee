# Đối chiếu Shopee & eShop

Trang web gộp 2 script `doi_chieu.py` và `doi_chieu_adjustment.py` thành một, chạy hoàn toàn trong trình duyệt. File dữ liệu **không được tải lên máy chủ nào**, mọi xử lý chạy ngay trên máy người dùng.

| Phần | File đầu vào (trang tự tìm trong mọi thư mục con) | File kết quả |
|---|---|---|
| 1. Đối chiếu đơn hàng (= `doi_chieu.py`) | `BaoCao_Shopee_YYYY-MM.xlsx`, `Chi_tiet_don_hang_theo_kenh.xlsx`, `BaoCao_Shopee_Tonghop_2026.xlsx` | `KẾT_QUẢ_ĐỐI_CHIẾU_SHOPEE_VỚI_ESHOP_YYYY-MM.xlsx`, `KẾT_QUẢ_ĐỐI_CHIẾU_ESHOP_VỚI_SHOPEE_YYYY-MM.xlsx` |
| 2. Đối chiếu Adjustment (= `doi_chieu_adjustment.py`) | các file `Income...` (sheet Adjustment), file `tong_hop_don` (sheet Trả hàng + Bồi thường), Phân loại KHO (tuỳ chọn) | `Doi_chieu_Adjustment_va_eShop.xlsx` hoặc `..._T10-2026.xlsx` |

## Phần dùng chung đã gộp gọn

- **Một lần quét thư mục** cho cả 2 phần, nhận file theo từ khoá trong tên (không dấu, không phân biệt hoa thường, đổi cả đ → d).
- **BaoCao_Shopee_Tonghop** chỉ đọc 1 lần: phần 1 dùng để tra "ĐH Tháng N", phần 2 dùng làm Phân loại KHO (khi không có file `phan_loai_kho` riêng).
- **Một ô chọn tháng** thay cho câu hỏi "Nhập tháng" (nhận `10`, `10/2026`, `10-2026`, `2026-10`, `T10`; để trống = tất cả). Để trống: phần 1 lấy file BaoCao_Shopee tháng mới nhất như script cũ, phần 2 lấy tất cả các tháng. Chọn tháng: phần 1 dùng file BaoCao_Shopee đúng tháng đó, phần 2 chỉ lấy Adjustment tháng đó.
- Chung bộ đọc Excel, bộ ghi Excel có định dạng (mỗi file kết quả giữ đúng font, màu, độ rộng cột như script gốc).

## Cách dùng

1. Mở trang bằng **Chrome hoặc Edge** trên máy tính.
2. Bấm **Kết nối thư mục**, chọn thư mục lớn chứa dữ liệu. Trang quét cả thư mục con (ví dụ `Thang_07/`, `Thang_08/` chứa file Income) và hiện đường dẫn từng file tìm được.
3. Chọn tháng (hoặc để trống), bấm **Chạy cả hai** hoặc chạy từng phần. File kết quả được ghi thẳng vào thư mục đã kết nối, đúng tên như script Python. Có thêm nút tải về.
4. Lần sau bấm **Dùng lại thư mục** là chạy tiếp; bấm **Quét lại** khi vừa thả file mới vào.

Trình duyệt khác (Safari, Firefox) dùng nút **Chọn thư mục** hoặc **Chọn từng file**; kết quả sẽ được tải về máy.

Nếu cùng một loại file có nhiều bản (ví dụ 2 file Chi_tiet ở 2 thư mục), trang dùng file sửa gần nhất và ghi rõ đường dẫn. Bỏ qua file tạm `~$` và các file kết quả cũ.

## Thay đổi so với script cũ

- Không cần file `tra_hang.xlsx` nữa: ở file kết quả eShop với Shopee, hóa đơn nào có chữ **TH** trong Số hóa đơn được ghi là **Trả hàng** (vẫn xét sau bước khớp "ĐH Tháng N" như cũ).

## Đã kiểm tra

Chạy 2 script Python gốc và trang web trên cùng các bộ dữ liệu mẫu cùng cấu trúc (nhiều ca biên: dòng trống, cột trùng tên, ô "N/A", ngày dạng chữ, file Income không có sheet Adjustment, thư mục con lồng nhau), rồi so từng ô cả giá trị lẫn định dạng: **0 khác biệt**, kể cả khi chọn tháng 7, 8, 9 và khi chạy trong Chrome thật. Bộ lớn (file Tổng hợp 150.000 dòng, Shopee 20.000 dòng): Python mất 55 giây, trang web khoảng 5 giây, kết quả trùng khớp 524.894 ô.

Một khác biệt nhỏ có chủ ý: nếu file Shopee có dòng **trống mã đơn hàng**, pandas 2.x ghép nhầm dòng đó với dòng chữ ký cuối file eShop; trang web (và pandas 3.x) ghi `#N/A`.

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub, tải `index.html` và `README.md` lên.
2. Vào **Settings → Pages**, phần *Build and deployment* chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1-2 phút, link có dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

`index.html` đã gộp sẵn thư viện SheetJS 0.18.5 (dự phòng) và bộ đọc Excel nhanh, mở trực tiếp file bằng Chrome/Edge cũng chạy được, không cần mạng. Muốn sửa tên cột, từ khoá tên file hay tên file kết quả, mở `index.html`, tìm `CẤU HÌNH`.
