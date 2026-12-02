# Web thiệp trên GitHub Pages

## Cách hoạt động

Một file `index.html`, hai cách mở:

| Mở bằng | Thấy gì |
|---|---|
| `https://s1mple8254.github.io/mylove/` | Khung nhập + bản xem trước (trang của bạn) |
| `https://s1mple8254.github.io/mylove/#t=...` (link trong mã QR) | Chỉ thiệp, không có khung nhập |

Phần `#t=...` chính là nội dung thiệp (tên, ngày sinh, người gửi, lời chúc) đã được nén lại.
Người nhận quét mã → web đọc phần đó → vẽ thiệp. Không có file nào được lưu hay đưa lên đâu cả.

## Làm một lần

Repo `mylove` → **Add file → Upload files** → kéo **`index.html` và 3 thư mục `cung`, `mua`, `linhvat`**
vào (đè file cũ) → **Commit changes**. Đợi 1–2 phút để GitHub Pages cập nhật.

Trong repo phải có đúng cấu trúc:

```
index.html
cung/     aries.webp … pisces.webp      12 rồng cung hoàng đạo (in trên thư + con tem)
mua/      xuan.webp ha.webp thu.webp dong.webp   cảnh nền 4 mùa
linhvat/  ty.webp suu.webp … hoi.webp   con giáp ôm thư (tho.webp là con thỏ, chưa dùng)
```

Thiếu hình nào thì phần đó tự quay về hình vẽ sẵn, thiệp vẫn chạy.
Tuổi Mão dùng con mèo vẽ sẵn; muốn đổi thì thêm `linhvat/mao.webp` và báo để sửa code.

## Mỗi thiệp

1. Mở `https://s1mple8254.github.io/mylove/`.
2. Nhập tên, ngày sinh, người gửi, lời chúc.
3. Bấm **Tạo link & QR** → **Tải mã QR (PNG)** hoặc **Sao chép link** để gửi.

Xong. Không cần GitHub, token hay upload gì thêm.

## Lưu ý

- Sửa thiệp → link và mã QR đổi theo (vì nội dung nằm trong link), nhớ gửi mã mới.
  Link cũ vẫn mở được bản cũ.
- Danh sách "Thiệp đã tạo trên máy này" chỉ lưu trong trình duyệt bạn dùng; xóa khỏi danh sách
  không làm link đã gửi ngừng hoạt động.
- Ai có link đều đọc được nội dung thiệp, nên đừng ghi thông tin nhạy cảm.
- Thiệp không có hình riêng của người nhận (hình không nhét vừa vào mã QR). Hình trang trí
  (rồng cung hoàng đạo, sau này là nền mùa và cây) nằm sẵn trên web nên dùng được.
- Khi giao diện được sửa: chép `thiep-sao-troi.html` thành `index.html` rồi upload đè lên repo.
