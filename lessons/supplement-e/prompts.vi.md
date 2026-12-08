# Khóa bổ sung E: Tập prompt

Toàn văn các prompt và lệnh xuất hiện trong slide (`slides/OpenDesk_Supplement-E_vi.pdf`). Chép từ đây rồi gửi cho OpenCode. Phần trong `〈 〉` thì thay bằng của bạn.

## 1-4 Cài uv (tự gõ trong terminal của bạn)

```sh
# Mac
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 1-5 Tạo thư mục làm việc và nối (tự gõ trong terminal của bạn)

```sh
opencode mcp add blender -- uvx --from "git+https://projects.blender.org/lab/blender_mcp.git@v1.0.3#subdirectory=mcp" blender-mcp
```

## 1-6 Cho AI đọc scene

```text
Hãy dùng công cụ MCP của Blender để liệt kê tên và loại của các object trong scene đang mở. Nếu không dùng được công cụ thì hãy nói như vậy.
```

## 3-1 Cho AI tạo thứ bạn muốn

```text
Tạo một phòng khách 4 m × 5 m quanh gốc tọa độ. Đặt sàn, tường, sofa, bàn thấp, kệ TV; tách object theo từng món đồ và đặt tên
```

## 3-2 Cho AI phân tích

```text
Phân tích mô hình vừa tạo. Với từng object, lập bảng số đỉnh, số polygon (số tam giác), kích thước, vị trí gốc, số material
```

## 3-3 Sửa bằng chỉ dẫn thêm

```text
Đưa sofa cách tường 0,3 m và quay về phía trước kệ TV
```

```text
Đổi bàn thấp sang màu vân gỗ, làm mặt bàn mỏng hơn một chút
```

```text
Giữ vẻ ngoài gần như cũ, giảm số polygon của sofa xuống còn một nửa trở xuống
```

## 3-3 Cho phân tích lại và so sánh

```text
Phân tích lại lần nữa, so với bảng lúc nãy và cho biết cái gì đã thay đổi
```

## 4-2 Đưa ảnh và bảng kích thước để AI làm

```text
Hãy làm món đồ này trong Blender đúng như ảnh (01_撮影画像) và bảng kích thước (03_仕様書) trong 〈thư mục đồ〉. Hình và cách lắp theo ảnh, kích thước theo bảng kích thước trong spec. Đơn vị mm, gốc ở tâm sàn. Mỗi bộ phận là một object riêng, đặt tên bằng tiếng Anh
```

## 7-2 Cho AI lập bảng, so với màn hình

```text
Đọc lại trạng thái scene hiện tại, rồi với từng bộ phận lập bảng kích thước (mm), Location, Scale, số tam giác. Đánh dấu chỗ khác với bảng kích thước trong spec
```

## 7-3 Chọn rồi mới nhờ

```text
Sửa cái chân đang chọn theo bảng kích thước trong spec. Đặt độ cao bắt đầu thon là Z=652 mm (mép dưới diềm), giữ tiết diện ở sàn 40 × 40 mm. Đừng đổi bộ phận khác. Xong thì trả về Z của vị trí bắt đầu thon, kích thước và Scale của chân đó
```

## 7-3 Còn thời gian thì sửa nốt

```text
Sửa 3 chân còn lại theo cách tương tự. Đừng đổi bộ phận khác
```

## 8-4 Cho AI sửa về kích thước thật

```text
Đọc lại trạng thái scene hiện tại. Đưa object đang chọn về 〈kích thước〉. Đừng đổi tỉ lệ dài, rộng, cao; phóng to cả khối với cùng một hệ số. Xoay để phía trước hướng về −Y, dời gốc về tâm mặt dưới cùng (chỗ chạm sàn), đặt ở gốc của scene. Cuối cùng apply Rotation và Scale thành 0 và 1. Xong thì trả về kích thước đã đưa về và căn cứ, dài, rộng, cao (mm), Location, Rotation, Scale, số tam giác
```

## 9-3 Cho AI đo

```text
Đọc points.exr (vị trí 3D của từng điểm ảnh, đơn vị m, gốc là camera đã chụp) và normal.exr (hướng mặt của từng điểm ảnh) trong thư mục làm việc. Khớp mặt phẳng cho các điểm ảnh hướng lên, chỉnh hướng và độ cao để mặt đất nằm ngang ở Z=0. Tiếp theo, gom các điểm ảnh cùng hướng pháp tuyến và liền vị trí để cắt ra các mặt phẳng. Lập bảng tối đa 20 mặt lớn nhất gồm hướng (lên, trái, phải, phía camera), vị trí và kích thước (m). Trả về cả độ cao camera và góc nhìn của ảnh
```

## 9-3 Cho AI dựng

```text
So bảng lúc nãy với ảnh gốc, phán đoán mặt đất, tường, bậc…, rồi dựng bằng hộp và tấm. Kích thước dùng giá trị trong bảng, đừng quyết bằng mắt. Chỗ không có trong ảnh (độ cao tòa nhà, mặt sau) có thể quyết theo ước lượng. Trả về danh sách mặt nào đã làm thành gì
```

## 9-3 Cho AI đặt mô hình

```text
Đọc lại trạng thái scene hiện tại. Đặt object vừa đưa vào lên chỗ trống trên mặt đất của hiện trường, theo hướng của mặt đất. Cho mép dưới của chỗ chạm sàn (bánh xe, chân…) chạm mặt đất, đừng để lún vào đất. Đừng đổi kích thước và hình. Xong thì trả về Location, Rotation, và chênh lệch giữa mép dưới của từng chỗ chạm sàn với độ cao mặt đất
```
