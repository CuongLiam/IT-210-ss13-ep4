# BÀI 4 – TRUY VẤN HQL TÌM THUỐC HẾT HẠN

## 1. Mục tiêu

### Kiến thức

* Hiểu HQL (Hibernate Query Language)
* Phân biệt HQL và Native SQL
* Hiểu cơ chế truyền tham số an toàn

### Kỹ năng

* Viết truy vấn HQL bằng `session.createQuery()`
* Truyền parameter bằng `:paramName`
* Tìm kiếm dữ liệu theo Entity

---

# 2. Bối cảnh nghiệp vụ

Dược sĩ cần tìm:

```text
các loại thuốc đã hết hạn
```

Điều kiện:

```text
expiryDate < ngày hiện tại
```

---

# 3. Vấn đề hiện tại

Hệ thống cũ dùng SQL thuần:

```sql
SELECT * FROM medicines
WHERE expiry_date < NOW()
```

---

# 4. Nhược điểm của SQL thuần

## ❌ Phụ thuộc trực tiếp Database

Code Java đang phụ thuộc:

* tên bảng
* tên cột
* cú pháp DB

Ví dụ:

```text
expiry_date
```

nếu đổi thành:

```text
expired_at
```

→ toàn bộ query bị lỗi.

---

# 5. HQL là gì?

## ✅ HQL (Hibernate Query Language)

HQL thao tác trên:

```text
Entity Object
```

thay vì:

```text
Table Database
```

---

## Ví dụ HQL

```java
FROM Medicine m
WHERE m.expiryDate < :today
```

Hibernate sẽ tự:

```text
HQL → SQL phù hợp Database
```

---

# 6. So sánh HQL và Native Query

| Tiêu chí          | HQL    | Native SQL |
| ----------------- | ------ | ---------- |
| Làm việc với      | Entity | Table      |
| Phụ thuộc DB      | Thấp   | Cao        |
| Dễ bảo trì        | Cao    | Thấp       |
| Tự mapping Object | Có     | Không      |
| Tính portable     | Cao    | Thấp       |
| Dễ đổi Database   | Có     | Khó        |

---

# 7. Tại sao HQL an toàn hơn?

## ✅ HQL dùng Entity thay vì tên bảng

Ví dụ:

```java
FROM Medicine
```

→ Hibernate tự mapping:

```text
Medicine ↔ medicines
```

---

## ✅ Nếu đổi tên cột trong DB

Chỉ cần sửa:

```java
@Column(name = "new_column")
```

→ không cần sửa toàn bộ query.

---

# 8. Truyền tham số an toàn

## ❌ Không nên nối chuỗi

```java
"FROM Medicine WHERE name = '" + keyword + "'"
```

→ dễ bị:

```text
SQL Injection
```

---

## ✅ Dùng named parameter

```java
:name
```

→ Hibernate tự escape dữ liệu.

---

# 9. Entity Medicine

## 📄 Medicine.java

```java
@Entity
@Table(name = "medicines")
public class Medicine {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String unit;

    private LocalDate expiryDate;

    // getter setter
}
```

---

# 10. Repository dùng HQL

## 📄 MedicineRepository.java

```java
package com.pharmacy.repository;

import com.pharmacy.entity.Medicine;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.springframework.stereotype.Repository;

import java.time.LocalDate;
import java.util.List;

@Repository
public class MedicineRepository {

    private final SessionFactory sessionFactory;

    public MedicineRepository(SessionFactory sessionFactory) {
        this.sessionFactory = sessionFactory;
    }

    public List<Medicine> findExpiredMedicines() {

        Session session =
                sessionFactory.getCurrentSession();

        String hql = """
                FROM Medicine m
                WHERE m.expiryDate < :today
                """;

        return session.createQuery(hql, Medicine.class)
                .setParameter("today", LocalDate.now())
                .getResultList();
    }
}
```

---

# 11. Giải thích code

## ✅ createQuery()

```java
session.createQuery(hql, Medicine.class)
```

→ tạo HQL query.

---

## ✅ :today

```java
WHERE m.expiryDate < :today
```

→ named parameter.

---

## ✅ setParameter()

```java
.setParameter("today", LocalDate.now())
```

→ truyền dữ liệu an toàn.

---

# 12. Luồng hoạt động

```text
Java Code
    ↓
HQL Query
    ↓
Hibernate Parser
    ↓
SQL tương ứng DB
    ↓
Database
    ↓
Mapping Result → Medicine Object
```

---

# 13. Ví dụ SQL Hibernate sinh ra

```sql
SELECT *
FROM medicines
WHERE expiry_date < '2026-05-12'
```

---

# 14. Kết quả đạt được

* Truy vấn thuốc hết hạn thành công
* Không phụ thuộc trực tiếp tên bảng
* Hạn chế SQL Injection
* Code dễ bảo trì hơn

---

# 15. Kết luận

* HQL giúp thao tác dữ liệu theo hướng đối tượng
* An toàn và dễ bảo trì hơn Native SQL
* Named Parameter giúp tránh SQL Injection
* Hibernate hỗ trợ tự động mapping giữa Java và Database

---
