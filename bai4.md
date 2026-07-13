# BÀI 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên cần thiết

Trong bài này cần viết unit test cho 2 class:

* `TransactionParser`
* `LedgerBalanceCalculator`

Mục tiêu là kiểm thử các trường hợp dữ liệu biên trước khi đưa phân hệ kiểm soát giao dịch của SecureBank lên môi trường UAT.

---

## 1.1. Kịch bản kiểm thử cho TransactionParser

Class `TransactionParser` có nhiệm vụ parse chuỗi JSON thô thành danh sách `List<TransactionDTO>`. Vì dữ liệu đến từ hệ thống Core Banking cũ nên có thể bị lỗi, thiếu trường hoặc sai định dạng.

Các test case cần có:

### Test case 1: Chuỗi JSON rỗng

Đầu vào:

```text
""
```

Kết quả mong đợi:

```text
Trả về danh sách rỗng.
Không ném exception.
```

Ý nghĩa: Parser phải xử lý an toàn khi hệ thống cũ gửi dữ liệu rỗng.

---

### Test case 2: JSON sai định dạng

Đầu vào:

```json
[
  { "id": "TX001", "amount": 100000
```

Kết quả mong đợi:

```text
Trả về danh sách rỗng.
Không làm sập chương trình.
```

Ý nghĩa: Nếu JSON bị lỗi cú pháp, parser phải bắt lỗi và trả về kết quả an toàn.

---

### Test case 3: JSON chứa số tiền âm

Đầu vào:

```json
[
  {
    "id": "TX001",
    "amount": -100000,
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:15:30"
  }
]
```

Kết quả mong đợi:

```text
Giao dịch bị bỏ qua.
Trả về danh sách rỗng.
```

Ý nghĩa: Theo nghiệp vụ ngân hàng, `amount` phải lớn hơn 0.

---

### Test case 4: JSON đúng định dạng

Đầu vào:

```json
[
  {
    "id": "TX001",
    "amount": 100000,
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:15:30"
  }
]
```

Kết quả mong đợi:

```text
Trả về danh sách có 1 TransactionDTO.
id = TX001.
amount = 100000.
status = SUCCESS.
localDateTime parse đúng.
```

Ý nghĩa: Đảm bảo parser hoạt động đúng với dữ liệu hợp lệ.

---

## 1.2. Kịch bản kiểm thử cho LedgerBalanceCalculator

Class `LedgerBalanceCalculator` có nhiệm vụ tính tổng số dư tài khoản theo chi nhánh ngân hàng.

Các test case cần có:

### Test case 1: Danh sách Account null

Đầu vào:

```java
accounts = null
```

Kết quả mong đợi:

```text
Trả về 0.
Không ném exception.
```

Ý nghĩa: Calculator phải xử lý an toàn khi không có danh sách tài khoản.

---

### Test case 2: Danh sách Account rỗng

Đầu vào:

```java
accounts = List.of()
```

Kết quả mong đợi:

```text
Trả về 0.
```

Ý nghĩa: Không có tài khoản thì tổng số dư phải bằng 0.

---

### Test case 3: Danh sách chứa account null hoặc số dư âm

Đầu vào gồm:

```text
null account
account có balance = -50000
```

Kết quả mong đợi:

```text
Bỏ qua account null.
Bỏ qua account có số dư âm.
Trả về 0 nếu không có account hợp lệ.
```

Ý nghĩa: Hệ thống không được cộng các tài khoản lỗi hoặc số dư không hợp lệ.

---

### Test case 4: Kiểm thử lọc theo trạng thái activeOnly

Trường hợp:

```text
activeOnly = true
```

Kết quả mong đợi:

```text
Chỉ cộng tài khoản có status = ACTIVE.
Không cộng tài khoản INACTIVE.
```

Trường hợp:

```text
activeOnly = false
```

Kết quả mong đợi:

```text
Có thể cộng cả tài khoản ACTIVE và INACTIVE nếu đúng branch và balance > 0.
```

Ý nghĩa: Đảm bảo logic lọc trạng thái hoạt động đúng yêu cầu nghiệp vụ.

---

## 2. Nội dung Prompt kiểm thử logic do em thiết kế

```text
Hãy đóng vai trò là Senior QA Engineer chuyên viết Unit Test cho Java 17, Spring Boot, JUnit 5 và Mockito.

Bối cảnh:
SecureBank chuẩn bị đưa phân hệ kiểm soát giao dịch lên môi trường UAT. Em cần viết unit test cho 2 class:
1. TransactionParser
2. LedgerBalanceCalculator

Class TransactionParser có nhiệm vụ:
- Nhận vào raw JSON string.
- Parse danh sách giao dịch bằng Jackson ObjectMapper.
- Trả về List<TransactionDTO>.
- Bỏ qua giao dịch lỗi.
- Không làm sập toàn bộ tiến trình nếu một dòng dữ liệu bị lỗi.

TransactionDTO là Java record gồm:
- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

Class LedgerBalanceCalculator có nhiệm vụ:
- Tính tổng balance của danh sách Account theo branch.
- Nếu activeOnly = true thì chỉ tính account có status = "ACTIVE".
- Chỉ cộng các account có balance > 0.
- Bỏ qua account null.
- Bỏ qua balance không hợp lệ như số âm, NaN hoặc Infinity.

Công nghệ yêu cầu:
- Java 17.
- JUnit 5.
- Mockito.
- Sử dụng @ExtendWith(MockitoExtension.class).
- Sử dụng @Mock, @Spy hoặc @InjectMocks phù hợp.
- Với TransactionParser, có thể dùng @Spy ObjectMapper thật để parse JSON thực tế.
- Với LedgerBalanceCalculator, có thể dùng @Mock Account để kiểm soát dữ liệu test.
- Dùng AssertJ hoặc JUnit Assertions đều được.
- Code test phải sạch, rõ ràng.
- Tên test method phải mô tả rõ hành vi kiểm thử.
- Có chú thích chi tiết bằng tiếng Việt.

Yêu cầu test case đối với TransactionParser:
1. parse_shouldReturnEmptyList_whenRawJsonIsBlank
   - Input là chuỗi rỗng.
   - Kỳ vọng trả về list rỗng.

2. parse_shouldReturnEmptyList_whenJsonFormatIsInvalid
   - Input là JSON sai cú pháp.
   - Kỳ vọng trả về list rỗng, không ném exception.

3. parse_shouldSkipTransaction_whenAmountIsNegative
   - Input là JSON hợp lệ về cú pháp nhưng amount âm.
   - Kỳ vọng giao dịch bị bỏ qua.

4. parse_shouldReturnTransactionList_whenJsonIsValid
   - Input là JSON đúng định dạng, amount > 0, status hợp lệ, transactionDate hợp lệ.
   - Kỳ vọng trả về đúng TransactionDTO.

Yêu cầu test case đối với LedgerBalanceCalculator:
1. calculateTotalBalance_shouldReturnZero_whenAccountListIsNull
   - Input accounts = null.
   - Kỳ vọng trả về 0.

2. calculateTotalBalance_shouldReturnZero_whenAccountListIsEmpty
   - Input accounts rỗng.
   - Kỳ vọng trả về 0.

3. calculateTotalBalance_shouldIgnoreNullAccountAndNegativeBalance
   - Input gồm null account và account có balance âm.
   - Kỳ vọng trả về 0.

4. calculateTotalBalance_shouldOnlyIncludeActiveAccounts_whenActiveOnlyIsTrue
   - Input gồm account ACTIVE và INACTIVE cùng branch.
   - activeOnly = true.
   - Kỳ vọng chỉ cộng account ACTIVE.

5. calculateTotalBalance_shouldIncludeActiveAndInactiveAccounts_whenActiveOnlyIsFalse
   - Input gồm account ACTIVE và INACTIVE cùng branch.
   - activeOnly = false.
   - Kỳ vọng cộng cả hai nếu balance > 0.

6. calculateTotalBalance_shouldIgnoreAccountFromDifferentBranch
   - Input có account khác branch.
   - Kỳ vọng không cộng account khác branch.

Yêu cầu đầu ra:
1. Giải thích ngắn gọn chiến lược test.
2. Viết mã nguồn TransactionParserTest hoàn chỉnh.
3. Viết mã nguồn LedgerBalanceCalculatorTest hoàn chỉnh.
4. Mỗi test case phải có chú thích tiếng Việt.
5. Không cần viết lại code production nếu không cần thiết.
```

---

## 3. Minh chứng chạy thực tế: Text log phản hồi AI chứa mã nguồn JUnit 5 hoàn chỉnh

## 3.1. Phản hồi AI: Chiến lược kiểm thử

Dưới đây là bộ unit test đề xuất cho `TransactionParser` và `LedgerBalanceCalculator`.

Chiến lược kiểm thử:

* Với `TransactionParser`, test tập trung vào khả năng chịu lỗi khi parse dữ liệu JSON thô từ hệ thống cũ.
* Các trường hợp như JSON rỗng, JSON sai cú pháp, amount âm phải không làm sập chương trình.
* Với JSON hợp lệ, parser phải trả về đúng `TransactionDTO`.
* Với `LedgerBalanceCalculator`, test tập trung vào dữ liệu biên của danh sách account.
* Các trường hợp `null`, danh sách rỗng, account null, balance âm, sai branch và activeOnly đều cần được bao phủ.
* Mockito được sử dụng để mock `Account`, giúp kiểm soát giá trị trả về của `getBranch()`, `getStatus()` và `getBalance()`.

---

# 3.2. Mã nguồn TransactionParserTest

```java
package com.securebank.transaction;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Spy;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    /**
     * Dùng @Spy để sử dụng ObjectMapper thật.
     * Lý do: TransactionParser cần parse JSON thật trong unit test.
     * Nếu dùng @Mock hoàn toàn, ta phải tự stub readTree(),
     * làm test khó đọc và không kiểm tra đúng hành vi parse JSON.
     */
    @Spy
    private ObjectMapper objectMapper = new ObjectMapper();

    /**
     * Inject ObjectMapper vào TransactionParser.
     */
    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    void parse_shouldReturnEmptyList_whenRawJsonIsBlank() {
        // Arrange: Chuỗi JSON rỗng từ hệ thống legacy
        String rawJson = "";

        // Act: Gọi parser
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert: Không có giao dịch hợp lệ nào được trả về
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    void parse_shouldReturnEmptyList_whenJsonFormatIsInvalid() {
        // Arrange: JSON sai cú pháp, thiếu dấu đóng object/array
        String rawJson = """
                [
                  { "id": "TX001", "amount": 100000, "status": "SUCCESS"
                """;

        // Act: Parser phải tự bắt lỗi parse JSON
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert: Trả về list rỗng, không làm sập chương trình
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    void parse_shouldSkipTransaction_whenAmountIsNegative() {
        // Arrange: JSON hợp lệ về cú pháp nhưng amount âm
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": -100000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T10:15:30"
                  }
                ]
                """;

        // Act: Gọi parser
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert: Giao dịch bị bỏ qua vì amount không hợp lệ
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    void parse_shouldReturnTransactionList_whenJsonIsValid() {
        // Arrange: Một giao dịch hợp lệ
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 100000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T10:15:30"
                  }
                ]
                """;

        // Act: Gọi parser
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert: Parser trả về đúng một TransactionDTO
        assertNotNull(result);
        assertEquals(1, result.size());

        TransactionDTO transaction = result.get(0);

        assertEquals("TX001", transaction.id());
        assertEquals(0, new BigDecimal("100000").compareTo(transaction.amount()));
        assertEquals("SUCCESS", transaction.status());
        assertEquals(LocalDateTime.of(2026, 7, 13, 10, 15, 30), transaction.localDateTime());
    }
}
```

---

# 3.3. Mã nguồn LedgerBalanceCalculatorTest

```java
package com.securebank.ledger;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    /**
     * InjectMocks giúp Mockito khởi tạo class cần test.
     * LedgerBalanceCalculator không có dependency bên ngoài,
     * nhưng vẫn dùng @InjectMocks để giữ style test thống nhất.
     */
    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    /**
     * Mock các Account để chủ động điều khiển branch, status và balance.
     */
    @Mock
    private Account activeAccount;

    @Mock
    private Account inactiveAccount;

    @Mock
    private Account negativeBalanceAccount;

    @Mock
    private Account differentBranchAccount;

    @Test
    void calculateTotalBalance_shouldReturnZero_whenAccountListIsNull() {
        // Arrange: Danh sách account bị null
        List<Account> accounts = null;

        // Act: Gọi hàm tính tổng
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert: Không có account thì tổng phải bằng 0
        assertEquals(0, result);
    }

    @Test
    void calculateTotalBalance_shouldReturnZero_whenAccountListIsEmpty() {
        // Arrange: Danh sách account rỗng
        List<Account> accounts = List.of();

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert
        assertEquals(0, result);
    }

    @Test
    void calculateTotalBalance_shouldIgnoreNullAccountAndNegativeBalance() {
        // Arrange:
        // Danh sách gồm một phần tử null và một account có balance âm.
        when(negativeBalanceAccount.getBranch()).thenReturn("HCM");
        when(negativeBalanceAccount.getStatus()).thenReturn("ACTIVE");
        when(negativeBalanceAccount.getBalance()).thenReturn(-50000.0);

        List<Account> accounts = List.of(
                null,
                negativeBalanceAccount
        );

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert:
        // null account bị bỏ qua.
        // account có balance âm cũng bị bỏ qua.
        assertEquals(0, result);
    }

    @Test
    void calculateTotalBalance_shouldOnlyIncludeActiveAccounts_whenActiveOnlyIsTrue() {
        // Arrange:
        // Có hai account cùng branch, nhưng chỉ account ACTIVE được cộng.
        when(activeAccount.getBranch()).thenReturn("HCM");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(100000.0);

        when(inactiveAccount.getBranch()).thenReturn("HCM");
        when(inactiveAccount.getStatus()).thenReturn("INACTIVE");
        when(inactiveAccount.getBalance()).thenReturn(50000.0);

        List<Account> accounts = List.of(activeAccount, inactiveAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert:
        // activeOnly = true nên chỉ cộng account ACTIVE.
        assertEquals(100000.0, result);
    }

    @Test
    void calculateTotalBalance_shouldIncludeActiveAndInactiveAccounts_whenActiveOnlyIsFalse() {
        // Arrange:
        // activeOnly = false nên cả ACTIVE và INACTIVE đều được cộng
        // nếu đúng branch và balance > 0.
        when(activeAccount.getBranch()).thenReturn("HCM");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(100000.0);

        when(inactiveAccount.getBranch()).thenReturn("HCM");
        when(inactiveAccount.getStatus()).thenReturn("INACTIVE");
        when(inactiveAccount.getBalance()).thenReturn(50000.0);

        List<Account> accounts = List.of(activeAccount, inactiveAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", false);

        // Assert:
        // Tổng = 100000 + 50000
        assertEquals(150000.0, result);
    }

    @Test
    void calculateTotalBalance_shouldIgnoreAccountFromDifferentBranch() {
        // Arrange:
        // Account này có branch khác với branch cần tính.
        when(activeAccount.getBranch()).thenReturn("HCM");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(100000.0);

        when(differentBranchAccount.getBranch()).thenReturn("HN");
        when(differentBranchAccount.getStatus()).thenReturn("ACTIVE");
        when(differentBranchAccount.getBalance()).thenReturn(200000.0);

        List<Account> accounts = List.of(activeAccount, differentBranchAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert:
        // Chỉ account branch HCM được cộng.
        // Account branch HN bị bỏ qua.
        assertEquals(100000.0, result);
    }

    @Test
    void calculateTotalBalance_shouldIgnoreNaNAndInfinityBalance() {
        // Arrange:
        // Kiểm thử thêm dữ liệu số học bất thường.
        when(activeAccount.getBranch()).thenReturn("HCM");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(Double.NaN);

        when(inactiveAccount.getBranch()).thenReturn("HCM");
        when(inactiveAccount.getStatus()).thenReturn("ACTIVE");
        when(inactiveAccount.getBalance()).thenReturn(Double.POSITIVE_INFINITY);

        List<Account> accounts = List.of(activeAccount, inactiveAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HCM", true);

        // Assert:
        // NaN và Infinity phải bị bỏ qua để tránh kết quả tính toán sai.
        assertEquals(0, result);
    }
}
```

---

## 3.4. Giải thích ngắn gọn

Bộ unit test trên bao phủ các trường hợp biên quan trọng của cả hai class.

Với `TransactionParser`, các test đảm bảo parser không bị sập khi gặp JSON rỗng, JSON sai cú pháp hoặc giao dịch có số tiền âm. Đồng thời, test cũng kiểm tra parser trả về đúng DTO khi dữ liệu hợp lệ.

Với `LedgerBalanceCalculator`, các test đảm bảo class xử lý an toàn khi danh sách account null, rỗng, chứa account null hoặc chứa account có balance âm. Ngoài ra, các test cũng xác minh logic lọc theo `activeOnly`, lọc theo branch và bỏ qua các giá trị số học bất thường như `NaN` hoặc `Infinity`.

Việc dùng Mockito giúp kiểm soát dữ liệu trả về của `Account` mà không cần phụ thuộc vào database hoặc repository thật. Điều này đúng với bản chất của unit test: kiểm thử logic của class một cách độc lập, nhanh và ổn định.
