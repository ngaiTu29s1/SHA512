# SHA-512 Hash Implementation

## Mô tả
Chương trình thực hiện thuật toán hashing SHA-512 trong C++.

## Chức năng chính
- **Hàm xoay vòng và dịch bit**: `rotr()`, `shr()` dùng trong các phép tính SHA-512
- **Hàm logic**: `ch()` (conditional), `maj()` (majority)
- **Hàm biến đổi**: `S0()`, `S1()`, `s0()`, `s1()` dùng trong vòng lặp
- **Padding**: Chuẩn bị thông điệp theo tiêu chuẩn SHA-512
- **Hashing**: Xử lý khối thông điệp 1024-bit và tính toán giá trị hash

## Hằng số
- `K[80]`: 80 hằng số SHA-512
- `H[8]`: 8 giá trị khởi tạo

## Đầu vào/Đầu ra
- Đầu vào: Chuỗi ký tự
- Đầu ra: In thông tin debug về W values và các biến a-h ở round 0

## Cách sử dụng
```cpp
sha512_hash("crypto");
```

## Lưu ý
Hiện tại chỉ xử lý khối đầu tiên và in thông tin debug. Cần hoàn thiện để tính toán đầy đủ hash SHA-512 cho các thông điệp dài hơn.
