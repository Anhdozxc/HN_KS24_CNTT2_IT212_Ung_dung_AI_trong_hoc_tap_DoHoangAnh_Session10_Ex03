# BÀI TẬP 3: Đọc hiểu Code và Cập nhật Đặc tả Hệ thống

## 1. Prompt thiết kế

```text
Vai trò: Bạn là System Analyst, có nhiệm vụ phân tích mã nguồn và cập nhật đặc tả SRS.

Mục tiêu: Phân tích hàm addToCart trong CartService đã được index trong workspace, chỉ ra các lỗ hổng logic liên quan đến quantity và tồn kho, sau đó lập Business Rules để Dev vá lỗi.

Ngữ cảnh: Hàm nhận userId, productId và quantity; nếu sản phẩm đã có trong giỏ thì cộng thêm quantity, nếu chưa có thì tạo CartItem mới. Code hiện chỉ kiểm tra sản phẩm có tồn tại.

Ràng buộc: Phải kiểm tra quantity âm, bằng 0 và trường hợp tổng số lượng trong giỏ vượt quá Inventory. Nêu rõ hệ thống phải làm gì khi vi phạm; không tự suy đoán dữ liệu ngoài ngữ cảnh code và không viết mã nguồn thay thế.

Định dạng:
1. Lỗ hổng logic: liệt kê ngắn gọn từng lỗi và hậu quả.
2. Business Rules: bảng gồm Mã quy tắc, Quy tắc nghiệp vụ, Kết quả khi vi phạm.
Viết bằng tiếng Việt, rõ ràng, có thể dùng trực tiếp trong tài liệu SRS.
```

## 2. Kết quả phân tích và Business Rules

```text
Lỗ hổng logic:
- Hàm không kiểm tra quantity > 0, nên quantity âm có thể làm giảm số lượng trong giỏ hoặc tạo dữ liệu không hợp lệ.
- Hàm không kiểm tra tồn kho; khi cộng quantity vào CartItem hiện có, tổng số lượng có thể vượt Inventory.
- Việc kiểm tra và cập nhật cần nhất quán để tránh nhiều yêu cầu đồng thời làm số lượng trong giỏ vượt tồn kho.

| Mã quy tắc | Quy tắc nghiệp vụ | Kết quả khi vi phạm |
|---|---|---|
| BR-01 | Sản phẩm phải tồn tại trước khi được thêm vào giỏ. | Từ chối thao tác và thông báo không tìm thấy sản phẩm. |
| BR-02 | quantity phải là số nguyên lớn hơn 0. | Từ chối thao tác; không tạo hoặc cập nhật CartItem. |
| BR-03 | Sản phẩm phải còn tồn kho trước khi thêm vào giỏ. | Từ chối thao tác và thông báo sản phẩm đã hết hàng. |
| BR-04 | Với CartItem đã tồn tại, tổng số lượng mới = số lượng hiện có + quantity; tổng này không được vượt quá Inventory hiện có. | Từ chối cập nhật và giữ nguyên số lượng cũ trong giỏ. |
| BR-05 | Với CartItem mới, quantity yêu cầu không được vượt quá Inventory hiện có. | Từ chối tạo CartItem và thông báo số lượng vượt tồn kho. |
| BR-06 | Chỉ được lưu CartItem sau khi tất cả quy tắc kiểm tra đều hợp lệ. | Dữ liệu giỏ hàng không bị thay đổi khi có lỗi. |
| BR-07 | Khi có nhiều yêu cầu đồng thời, việc kiểm tra tồn kho và cập nhật giỏ hàng phải được thực hiện nhất quán trong cùng giao dịch hoặc cơ chế đồng bộ phù hợp. | Ngăn tổng số lượng được thêm vượt quá Inventory do xử lý đồng thời. |
| BR-08 | Tồn kho phải được kiểm tra lại tại thời điểm thanh toán vì số lượng hàng có thể thay đổi sau khi được thêm vào giỏ. | Không cho phép thanh toán số lượng vượt tồn kho thực tế. |
```
