# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích lỗi Clean Code của mã nguồn ban đầu

Đoạn mã `LedgerBalanceCalculator` ban đầu có nhiều điểm chưa đạt chuẩn Clean Code:

### a. Tên method và biến không rõ nghĩa

Method:

```java
calc(...)
```

không thể hiện rõ đang tính gì. Biến:

```java
list
a
```

quá ngắn, khó hiểu. Nên đổi thành:

```java
calculateTotalBalance(...)
accounts
account
```

### b. If-else lồng nhau quá sâu

Code có nhiều tầng `if` lồng nhau:

```java
if (list != null) {
    for (...) {
        if (a != null) {
            if (a.getBranch().equals(branch)) {
                ...
            }
        }
    }
}
```

Điều này làm code khó đọc, khó bảo trì và dễ phát sinh lỗi.

### c. Dễ bị NullPointerException

Đoạn này có thể gây lỗi:

```java
a.getBranch().equals(branch)
```

nếu `a.getBranch()` bị `null`.

Tương tự:

```java
a.getStatus().equals("ACTIVE")
```

cũng có thể lỗi nếu `status` bị `null`.

### d. Hardcode trạng thái

Giá trị:

```java
"ACTIVE"
```

được hardcode trực tiếp trong logic. Nên tách thành hằng số.

### e. Không có logging

Code không ghi log số lượng tài khoản được xử lý hoặc tổng tiền tính được. Trong hệ thống ngân hàng, logging giúp dễ theo dõi và kiểm tra lỗi vận hành.

### f. Dùng `double` cho tiền

Với nghiệp vụ tài chính, `double` có thể gây sai số. Tuy nhiên, vì mã nguồn ban đầu dùng `double`, bài này vẫn giữ `double` để không thay đổi quá nhiều phạm vi. Trong thực tế nên cân nhắc dùng `BigDecimal`.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao gồm 3 vòng

## Vòng 1: Robustness & Clean Code

```text
Hãy đóng vai trò là Java Clean Code Reviewer.

Tôi có class LedgerBalanceCalculator dùng để tính tổng số dư tài khoản theo chi nhánh ngân hàng.

Yêu cầu vòng 1:
1. Refactor code bằng kỹ thuật Return Early hoặc Guard Clauses.
2. Loại bỏ các if-else lồng nhau sâu.
3. Đổi tên method, tham số và biến theo chuẩn Clean Code.
4. Kiểm tra null an toàn cho danh sách account, từng account, branch và status.
5. Tách hằng số ACTIVE thay vì hardcode trực tiếp.
6. Giữ nguyên nghiệp vụ:
   - Chỉ cộng tài khoản thuộc đúng branch.
   - Nếu activeOnly = true thì chỉ cộng tài khoản ACTIVE.
   - Chỉ cộng balance > 0.
7. Sinh mã nguồn Java 17 hoàn chỉnh sau refactor.

Mã nguồn cần refactor:

import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;

        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }

        return total;
    }
}
```

---

## Vòng 2: Maintainability & OOP

```text
Tiếp tục refactor code ở vòng 1 theo hướng dễ bảo trì và phù hợp Java 17.

Yêu cầu vòng 2:
1. Tối ưu thuật toán bằng Java 17 Stream API.
2. Tách các điều kiện lọc thành method riêng:
   - isValidAccount
   - belongsToBranch
   - matchesActiveFilter
   - hasPositiveBalance
3. Bổ sung @Transactional(readOnly = true) cho method tính toán nếu class hoạt động trong môi trường Spring Boot.
4. Code phải ngắn gọn, dễ đọc, dễ unit test.
5. Giữ nguyên nghiệp vụ ban đầu.
6. Sinh mã nguồn Java hoàn chỉnh.
```

---

## Vòng 3: Logging & Context Tuning

```text
Tiếp tục tối ưu code ở vòng 2 theo chuẩn production-ready cho môi trường Spring Boot.

Yêu cầu vòng 3:
1. Tích hợp Lombok @Slf4j.
2. Log bằng log.info số lượng tài khoản đầu vào được duyệt qua.
3. Log bằng log.info tổng tiền tính được sau khi xử lý.
4. Không dùng System.out.println.
5. Giữ @Transactional(readOnly = true).
6. Giữ Java 17 Stream API.
7. Giữ các method nhỏ, dễ đọc, dễ test.
8. Không làm thay đổi nghiệp vụ:
   - Chỉ cộng tài khoản thuộc đúng branch.
   - Nếu activeOnly = true thì chỉ cộng tài khoản ACTIVE.
   - Chỉ cộng balance > 0.
9. Sinh mã nguồn Java LedgerBalanceCalculator tối ưu hoàn chỉnh.
```

---

## 3. Minh chứng chạy thực tế: Log phản hồi ở lượt chat cuối cùng

### AI Response

```text
Dưới đây là phiên bản LedgerBalanceCalculator đã được tối ưu theo chuẩn production-ready.

Các cải tiến chính:
1. Sử dụng Java 17 Stream API để loại bỏ vòng lặp và if lồng nhau.
2. Tách điều kiện lọc thành các method nhỏ, dễ đọc.
3. Thêm @Transactional(readOnly = true) cho method tính toán trong môi trường Spring Boot.
4. Tích hợp Lombok @Slf4j để ghi log thay cho System.out.println.
5. Log số lượng tài khoản đầu vào và tổng số dư sau khi tính toán.
6. Dùng hằng số ACTIVE_STATUS để tránh hardcode.
7. Sử dụng Objects.equals để tránh NullPointerException khi so sánh branch/status.
```

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly
    ) {
        int inputAccountCount = accounts == null ? 0 : accounts.size();

        log.info("Starting ledger balance calculation. inputAccountCount={}, branch={}, activeOnly={}",
                inputAccountCount, branch, activeOnly);

        if (accounts == null || accounts.isEmpty()) {
            log.info("Finished ledger balance calculation. totalBalance=0.0");
            return 0.0;
        }

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> matchesActiveFilter(account, activeOnly))
                .filter(this::hasPositiveBalance)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Finished ledger balance calculation. totalBalance={}", totalBalance);

        return totalBalance;
    }

    private boolean belongsToBranch(Account account, String branch) {
        return Objects.equals(account.getBranch(), branch);
    }

    private boolean matchesActiveFilter(Account account, boolean activeOnly) {
        if (!activeOnly) {
            return true;
        }

        return Objects.equals(ACTIVE_STATUS, account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() > 0;
    }
}
```

### Ghi chú

```text
Phiên bản này đã loại bỏ hoàn toàn if-else lồng nhau sâu trong logic chính. Method calculateTotalBalance chỉ còn mô tả luồng xử lý chính: lọc tài khoản hợp lệ, lọc theo chi nhánh, lọc theo trạng thái nếu cần, lọc số dư dương và tính tổng.
```

---

## 4. Kết luận

Chuỗi prompt 3 vòng giúp quá trình refactor có định hướng rõ ràng:

* **Vòng 1:** xử lý độ bền và Clean Code cơ bản.
* **Vòng 2:** tối ưu khả năng bảo trì bằng Stream API và OOP.
* **Vòng 3:** nâng cấp theo chuẩn production-ready với logging và Spring Boot context.

Cách làm này giúp AI cải tiến code từng bước, tránh sinh code sai nghiệp vụ hoặc thay đổi logic ban đầu.
