## Phần 1 - Phân tích logic

Nguyên nhân gốc rễ của vấn đề nằm ở dòng:

```
return products.toString();
```

### Vì sao lỗi xảy ra?

`products` là một `List<Product>`.

Khi gọi:

```
products.toString()
```

Java sẽ sử dụng phương thức `toString()` mặc định của `ArrayList`.

Kết quả trả về sẽ có dạng gần giống:

```
[ProductController$Product@1a2b3c, ProductController$Product@4d5e6f]
```

hoặc nếu override `toString()` thì cũng chỉ là chuỗi text thông thường:

```
[Product{id='HP001', name='Áo thun', price=199.0}]
```

Đây không phải JSON hợp lệ.

### Client mong đợi điều gì?

Các ứng dụng frontend/mobile thường mong đợi dữ liệu JSON như:

```
[
  {
    "id": "HP001",
    "name": "Áo thun 'Code is Life'",
    "price": 199000
  }
]
```

Nhưng Web Service hiện tại đang trả về:

* Chuỗi text (`String`)
* Không có cấu trúc JSON chuẩn
* Không thể parse bằng JSON parser

Do đó:

* Client parse JSON bị lỗi
* Có thể nhận nội dung rỗng
* Hoặc nhận kiểu `text/plain` thay vì `application/json`

### Spring Boot thực ra đã hỗ trợ tự động JSON

Khi dùng `@RestController`, Spring Boot tích hợp thư viện Jackson để:

* Chuyển object Java → JSON
* Tự động set `Content-Type: application/json`

Nhưng điều này chỉ xảy ra khi:

* **Đúng:** Bạn trả về object/list trực tiếp

```
return products;
```

* **Sai:** Không phải:

```
return products.toString();
```