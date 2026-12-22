# 3. Test method security

## Mục lục

1. [Gọi service trực tiếp](#31-gọi-service-trực-tiếp)
2. [Chủ sở hữu và người khác](#32-chủ-sở-hữu-và-người-khác)
3. [Không có user](#33-không-có-user)
4. [Dự đoán sai, test sửa lại](#34-dự-đoán-sai-test-sửa-lại)
5. [Test bean quyết định quyền](#35-test-bean-quyết-định-quyền)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Gọi service trực tiếp

Method security bảo vệ service bất kể ai gọi: controller, tác vụ định kỳ, service khác. Test nó trực tiếp, không qua HTTP:

```java
@SpringBootTest
@ActiveProfiles("t04")
class OrderServiceSecurityTest {
    @Autowired OrderService orders;
    ...
}
```

`@SpringBootTest` nạp `@EnableMethodSecurity` và proxy thật. `@WithMockUser` dùng được trên test không có MockMvc, vì nó chỉ đặt `SecurityContextHolder`.

---

## 3.2 Chủ sở hữu và người khác

```java
@Test
@WithMockUser(username = "alice")
void ownerCanRead() {
    assertThat(orders.find(1).owner()).isEqualTo("alice");
}

@Test
@WithMockUser(username = "alice")
void otherOwnerDenied() {
    assertThatThrownBy(() -> orders.find(2)).isInstanceOf(AuthorizationDeniedException.class);
}
```

Kết quả thật: đạt. Ở tầng service, từ chối là một ngoại lệ, không phải mã 403. Mã 403 chỉ xuất hiện khi ngoại lệ đi qua `ExceptionTranslationFilter` hoặc advice.

---

## 3.3 Không có user

```java
@Test
void noUserAtAll() {
    assertThatThrownBy(() -> orders.find(1)).isInstanceOf(IllegalArgumentException.class)
            .hasMessageContaining("Failed to evaluate expression");
    assertThatThrownBy(() -> orders.listOf("alice")).isInstanceOf(IllegalArgumentException.class);
    assertThatThrownBy(() -> orders.report()).isInstanceOf(AuthenticationCredentialsNotFoundException.class)
            .hasMessageContaining("An Authentication object was not found");
}
```

Kết quả thật: đạt. Phần 04 ghi chú 3 mục 3.6 đã giải thích ba kết quả khác nhau.

Test này mô tả đúng điều sẽ xảy ra khi một tác vụ định kỳ gọi service mà quên đặt user hệ thống.

---

## 3.4 Dự đoán sai, test sửa lại

Phiên bản đầu của test `noUserAtAll` chờ `AuthenticationCredentialsNotFoundException` cho cả `find(1)`. Kết quả thật:

```text
Expecting actual throwable to be an instance of:
  org.springframework.security.authentication.AuthenticationCredentialsNotFoundException
but was:
  java.lang.IllegalArgumentException: Failed to evaluate expression
  'returnObject.owner == authentication.name or hasRole('ADMIN')'
```

Lần sửa thứ hai chờ ngoại lệ đó cho `listOf`, kết quả thật cũng là `IllegalArgumentException`, lần này với biểu thức `'#owner == authentication.name'`. Chỉ `report()` dùng `hasAuthority` mới ra `AuthenticationCredentialsNotFoundException`.

Bài học: đừng viết test theo điều bạn **nghĩ** framework làm. Chạy, đọc thông báo thất bại, rồi quyết định hành vi đó có chấp nhận được không. Ở đây `@PostAuthorize` đã chạy method trước khi lỗi, điều nên biết trước khi dùng nó cho method có tác dụng phụ.

---

## 3.5 Test bean quyết định quyền

Khi quy tắc nằm trong một bean như `OrderAccess` ở phần 04, test bean đó như mọi lớp Java, không cần Spring:

```java
@Test
void ownerCanRead() {
    OrderAccess access = new OrderAccess(repo);
    Authentication alice = UsernamePasswordAuthenticationToken.authenticated("alice", null, List.of());
    assertThat(access.canRead(1, alice)).isTrue();
    assertThat(access.canRead(2, alice)).isFalse();
}
```

Test đơn vị chạy trong mili giây, kiểm tra hết các nhánh của quy tắc. Test với Spring chỉ cần một vài trường hợp để chắc annotation được gắn đúng.

---

## 3.6 Câu hỏi ôn tập

1. Vì sao test method security bằng cách gọi service trực tiếp?
2. Ở tầng service, bị từ chối là ngoại lệ gì?
3. Gọi method có `@PreAuthorize("hasAuthority(...)")` khi không có user thì sao? Với biểu thức dùng `authentication.name` thì sao?
4. Thông báo thất bại ở mục 3.4 cho biết gì về `@PostAuthorize`?
5. Vì sao nên tách quy tắc phức tạp vào một bean riêng?
