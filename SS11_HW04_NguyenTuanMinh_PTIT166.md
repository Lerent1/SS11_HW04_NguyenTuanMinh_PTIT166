# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Bạn là Senior Java Developer và Senior QA Automation Engineer có nhiều kinh nghiệm kiểm thử hệ thống Spring Boot.

## Mục tiêu
Thực hiện toàn bộ quy trình chuẩn bị Unit Test cho phương thức:

login(String username, String password)

## Ngữ cảnh

Hệ thống chưa có Database Test.

Không có source code của hàm login().

Hãy tự giả định một logic đăng nhập hợp lý dựa trên tên hàm và các kịch bản kiểm thử dưới đây.

Giả định:

- Đăng nhập thành công nếu username và password đúng.
- Sai mật khẩu thì trả về false.
- Tài khoản bị khóa thì trả về false.
- Username chứa chuỗi SQL Injection thì trả về false.
- Password rỗng thì trả về false.

## Yêu cầu

Sinh đồng thời:

### Phần 1

Tạo Mock Data dạng JSON gồm đúng 5 user đại diện cho:

1. Đăng nhập thành công.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. SQL Injection.
5. Mật khẩu rỗng.

Mỗi user gồm:

- username
- password
- accountLocked
- expectedResult
- description

### Phần 2

Viết mã nguồn Java sử dụng:

- Java 17
- JUnit 5

Yêu cầu:

- Đọc dữ liệu JSON.
- Duyệt từng test case.
- Gọi login(username, password).
- So sánh với expectedResult.
- Viết theo Parameterized Test.
- Thêm comment ngắn giải thích các đoạn quan trọng.

Không cần kết nối Database.

Nếu thiếu class hỗ trợ thì tự tạo giả lập tối thiểu để test có thể chạy.

## Định dạng đầu ra

1. Mock Data trong code block JSON.
2. Mã nguồn JUnit 5 trong code block Java.
3. Không giải thích ngoài hai code block.
```

---

## 2. Mock Data (JSON)

```json
[
  {
    "username": "admin",
    "password": "Admin@123",
    "accountLocked": false,
    "expectedResult": true,
    "description": "Đăng nhập thành công"
  },
  {
    "username": "admin",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Sai mật khẩu"
  },
  {
    "username": "lockedUser",
    "password": "Locked@123",
    "accountLocked": true,
    "expectedResult": false,
    "description": "Tài khoản bị khóa"
  },
  {
    "username": "' OR '1'='1",
    "password": "anything",
    "accountLocked": false,
    "expectedResult": false,
    "description": "SQL Injection"
  },
  {
    "username": "user01",
    "password": "",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Mật khẩu rỗng"
  }
]
```

---

## 3. Mã nguồn JUnit 5 (Java)

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.InputStream;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class UserAuthenticationTest {

    private final UserAuthentication authentication = new UserAuthentication();

    static Stream<TestUser> testData() throws Exception {
        ObjectMapper mapper = new ObjectMapper();

        InputStream inputStream =
                UserAuthenticationTest.class.getResourceAsStream("/users.json");

        List<TestUser> users = mapper.readValue(
                inputStream,
                new TypeReference<List<TestUser>>() {}
        );

        return users.stream();
    }

    @ParameterizedTest(name = "{index} - {0}")
    @MethodSource("testData")
    void testLogin(TestUser user) {

        // Giả lập trạng thái khóa tài khoản
        authentication.setAccountLocked(user.isAccountLocked());

        // Thực hiện đăng nhập
        boolean actual =
                authentication.login(user.getUsername(), user.getPassword());

        // So sánh kết quả mong đợi
        assertEquals(user.isExpectedResult(), actual);
    }
}

/* ===============================
   Mock Authentication
   =============================== */

class UserAuthentication {

    private boolean accountLocked;

    public void setAccountLocked(boolean accountLocked) {
        this.accountLocked = accountLocked;
    }

    public boolean login(String username, String password) {

        if (accountLocked)
            return false;

        if (password == null || password.isBlank())
            return false;

        if (username.contains("'")
                || username.toUpperCase().contains("OR"))
            return false;

        return username.equals("admin")
                && password.equals("Admin@123");
    }
}

/* ===============================
   Model đọc JSON
   =============================== */

class TestUser {

    private String username;
    private String password;
    private boolean accountLocked;
    private boolean expectedResult;
    private String description;

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public boolean isAccountLocked() {
        return accountLocked;
    }

    public void setAccountLocked(boolean accountLocked) {
        this.accountLocked = accountLocked;
    }

    public boolean isExpectedResult() {
        return expectedResult;
    }

    public void setExpectedResult(boolean expectedResult) {
        this.expectedResult = expectedResult;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}
```