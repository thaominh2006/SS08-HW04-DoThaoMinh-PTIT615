# BÀI 4: Thực hành Viết Unit Test

Bối cảnh: Chuẩn bị đưa phân hệ kiểm soát giao dịch SecureBank lên UAT
Vai trò: Senior QA Engineer
Mục tiêu: Thiết kế prompt và bộ unit test toàn diện cho TransactionParser và LedgerBalanceCalculator

---

## PHẦN 1 — Phác thảo kịch bản kiểm thử biên

### 1.1 TransactionParser — Test Cases

| # | Tên kịch bản | Đầu vào | Kết quả mong đợi | Loại test |
|---|---|---|---|---|
| T01 | JSON null | null | IllegalArgumentException | Negative |
| T02 | JSON chuỗi rỗng | "" | IllegalArgumentException | Negative |
| T03 | JSON chỉ khoảng trắng | "   " | IllegalArgumentException | Negative |
| T04 | JSON sai cú pháp hoàn toàn | "not-json" | IllegalArgumentException | Negative |
| T05 | JSON là object thay vì array | "{}" | IllegalArgumentException | Negative |
| T06 | JSON array rỗng | "[]" | List rỗng, size = 0 | Edge |
| T07 | id là chuỗi rỗng | {"id":"",...} | Dòng bị bỏ qua, List rỗng | Negative |
| T08 | id là null | {"id":null,...} | Dòng bị bỏ qua, List rỗng | Negative |
| T09 | id thiếu key | {amount, status, date} | Dòng bị bỏ qua, List rỗng | Negative |
| T10 | amount là chuỗi chữ "abc" | {"amount":"abc",...} | Dòng bị bỏ qua, List rỗng | Negative |
| T11 | amount âm (-1500) | {"amount":-1500,...} | Dòng bị bỏ qua, List rỗng | Negative |
| T12 | amount bằng 0 | {"amount":0,...} | Dòng bị bỏ qua, List rỗng | Negative |
| T13 | amount là chuỗi số hợp lệ | {"amount":"500000",...} | Dòng được chấp nhận | Edge |
| T14 | status là "PENDING" | {"status":"PENDING",...} | Dòng bị bỏ qua, List rỗng | Negative |
| T15 | status là "success" (chữ thường) | {"status":"success",...} | Dòng bị bỏ qua, List rỗng | Negative |
| T16 | transactionDate sai format | {"transactionDate":"31/12/2024"} | Dòng bị bỏ qua, List rỗng | Negative |
| T17 | transactionDate là null | {"transactionDate":null,...} | Dòng bị bỏ qua, List rỗng | Negative |
| T18 | Tất cả field hợp lệ, status SUCCESS | Đầy đủ, hợp lệ | List size = 1, DTO đúng | Positive |
| T19 | Tất cả field hợp lệ, status FAILED | Đầy đủ, status FAILED | List size = 1, DTO đúng | Positive |
| T20 | Mix 3 dòng: 1 hợp lệ, 2 lỗi | Array 3 phần tử | List size = 1 | Integration |

### 1.2 LedgerBalanceCalculator — Test Cases

| # | Tên kịch bản | Đầu vào | Kết quả mong đợi | Loại test |
|---|---|---|---|---|
| L01 | Danh sách accounts là null | null, "HN", false | BigDecimal.ZERO | Negative |
| L02 | Danh sách accounts rỗng | [], "HN", false | BigDecimal.ZERO | Edge |
| L03 | Danh sách chứa phần tử null | [null, account], "HN", false | Bỏ qua null, tính account hợp lệ | Negative |
| L04 | Account có balance âm | balance = -500, "HN", false | BigDecimal.ZERO | Negative |
| L05 | Account có balance bằng 0 | balance = 0, "HN", false | BigDecimal.ZERO | Edge |
| L06 | Account có balance null | balance = null, "HN", false | BigDecimal.ZERO | Negative |
| L07 | Account thuộc chi nhánh khác | branch = "SG", filter "HN" | BigDecimal.ZERO | Negative |
| L08 | activeOnly=true, status ACTIVE | 1 account ACTIVE có balance dương | Tổng = balance của account đó | Positive |
| L09 | activeOnly=true, status INACTIVE | 1 account INACTIVE có balance dương | BigDecimal.ZERO | Negative |
| L10 | activeOnly=false, mọi status | 1 ACTIVE + 1 INACTIVE, balance dương | Tổng = tổng cả 2 | Positive |
| L11 | Nhiều account hợp lệ | 3 account đúng chi nhánh, balance dương | Tổng chính xác của 3 balance | Positive |
| L12 | Mix đủ loại trong 1 danh sách | null + sai nhánh + âm + hợp lệ | Chỉ tính account hợp lệ | Integration |
| L13 | branchCode null | accounts, null, false | BigDecimal.ZERO (không match) | Negative |

---

## PHẦN 2 — Prompt Kiểm thử Logic

```
════════════════════════════════════════════════════════════
PROMPT: Unit Test Suite — SecureBank Transaction Module
════════════════════════════════════════════════════════════

## Vai trò
Bạn là Senior QA Engineer chuyên viết unit test cho hệ thống
tài chính ngân hàng. Nhiệm vụ: tạo bộ JUnit 5 test toàn diện
cho 2 class sau, bao phủ mọi trường hợp biên quan trọng.

## Mã nguồn cần kiểm thử

### Class 1: TransactionDTO (Java record)
public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

### Class 2: TransactionParser (@Component)
Phương thức công khai:
  List<TransactionDTO> parse(String rawJson)
Logic:
  - Ném IllegalArgumentException nếu rawJson null/blank
  - Ném IllegalArgumentException nếu JSON không hợp lệ
    hoặc không phải array
  - Với mỗi phần tử trong array:
      + id: không null, không blank
      + amount: parse được BigDecimal, phải > 0
      + status: chỉ "SUCCESS" hoặc "FAILED" (case-sensitive)
      + transactionDate: parse được LocalDateTime ISO-8601
  - Dòng lỗi: bỏ qua, ghi log.warn(), tiếp tục

### Class 3: LedgerBalanceCalculator (@Service)
Phương thức công khai:
  BigDecimal calculateBranchBalance(
      List<Account> accounts,
      String branchCode,
      boolean activeOnly)
Logic:
  - Trả về BigDecimal.ZERO nếu accounts null/rỗng
  - Bỏ qua phần tử null trong danh sách
  - Lọc theo branchCode (equals, null-safe)
  - Nếu activeOnly=true: chỉ lấy account có status "ACTIVE"
  - Chỉ cộng balance > 0
  - Trả về tổng BigDecimal

### Model Account (giả sử có getters):
String getBranch(), String getStatus(), BigDecimal getBalance()

## Yêu cầu kỹ thuật

1. FRAMEWORK: JUnit 5 (jupiter) + Mockito
   - Dùng @ExtendWith(MockitoExtension.class)
   - Dùng @Mock cho ObjectMapper (trong TransactionParserTest)
   - Dùng @InjectMocks cho class được test
   - Dùng @Test, @DisplayName, assertThrows, assertEquals,
     assertTrue, assertFalse, assertNotNull

2. CẤU TRÚC TEST CLASS:
   - 1 file test cho TransactionParser: TransactionParserTest.java
   - 1 file test cho LedgerBalanceCalculator:
     LedgerBalanceCalculatorTest.java
   - Mỗi test method: tên rõ nghĩa theo pattern
     shouldDoX_whenY()

3. KỊCH BAN KIEM THU bat buoc:

   TransactionParser:
   - JSON null → IllegalArgumentException
   - JSON chuỗi rỗng → IllegalArgumentException
   - JSON sai cú pháp → IllegalArgumentException
   - JSON là object {} thay vì array → IllegalArgumentException
   - JSON array rỗng [] → trả về List rỗng
   - Phần tử có id rỗng → bị bỏ qua
   - Phần tử có id null → bị bỏ qua
   - Phần tử có amount = "abc" → bị bỏ qua
   - Phần tử có amount âm → bị bỏ qua
   - Phần tử có amount = 0 → bị bỏ qua
   - Phần tử có status = "PENDING" → bị bỏ qua
   - Phần tử có status = "success" (chữ thường) → bị bỏ qua
   - Phần tử có transactionDate sai format → bị bỏ qua
   - Phần tử hợp lệ đầy đủ, status SUCCESS → có trong kết quả
   - Phần tử hợp lệ đầy đủ, status FAILED → có trong kết quả
   - Mix: array 3 phần tử, 1 hợp lệ + 2 lỗi → List size = 1

   LedgerBalanceCalculator:
   - accounts = null → trả về BigDecimal.ZERO
   - accounts = danh sách rỗng → BigDecimal.ZERO
   - Danh sách chứa phần tử null → bỏ qua null
   - Account balance âm → không cộng vào tổng
   - Account balance = 0 → không cộng vào tổng
   - Account balance null → không cộng vào tổng
   - Account thuộc chi nhánh khác → không tính
   - activeOnly=true, account ACTIVE + balance dương → được tính
   - activeOnly=true, account INACTIVE + balance dương → bị bỏ qua
   - activeOnly=false → cả ACTIVE lẫn INACTIVE đều được tính
   - Nhiều account hợp lệ → tổng chính xác
   - Mix đủ loại lỗi + 1 hợp lệ → chỉ tính account hợp lệ

4. CHÚ THÍCH: Toàn bộ comment, @DisplayName, và chú thích
   giải thích phải viết bằng tiếng Việt.

5. THIẾT LẬP DỮ LIỆU:
   - Dùng phương thức helper createValidJson() để tạo JSON mẫu
   - Dùng Mockito.mock(Account.class) hoặc tạo object thật
     tùy ngữ cảnh phù hợp

6. Xuất đầy đủ 2 file Java test hoàn chỉnh, có thể compile
   và chạy được ngay với Maven/Gradle.
════════════════════════════════════════════════════════════
```

---

## PHẦN 3 — Minh chứng chạy thực tế: AI Response Log

Mô hình: claude-sonnet-4-6 | Phương thức: Anthropic API /v1/messages

---

### File 1: TransactionParserTest.java (AI Output)

```java
package com.securebank.transaction.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.transaction.dto.TransactionDTO;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Bộ kiểm thử đơn vị cho class TransactionParser.
 *
 * Chiến lược kiểm thử: kiểm tra toàn bộ trường hợp biên
 * của quá trình parse JSON thô từ hệ thống Core Banking cũ.
 *
 * Ghi chú: TransactionParser dùng ObjectMapper nội bộ (khởi tạo trực tiếp),
 * nên test dùng @InjectMocks với ObjectMapper thật thay vì mock.
 */
@ExtendWith(MockitoExtension.class)
@DisplayName("Kiểm thử TransactionParser — Tất cả trường hợp biên")
class TransactionParserTest {

    // Dùng ObjectMapper thật vì parse JSON là logic cốt lõi cần kiểm tra thực tế
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        // Khởi tạo ObjectMapper thật và inject thủ công vào parser
        objectMapper = new ObjectMapper();
        objectMapper.findAndRegisterModules(); // Đăng ký JavaTimeModule cho LocalDateTime
        transactionParser = new TransactionParser(objectMapper);
    }

    // =========================================================================
    // NHÓM 1: Kiểm thử đầu vào không hợp lệ ở cấp JSON
    // =========================================================================

    @Test
    @DisplayName("Nên ném IllegalArgumentException khi JSON đầu vào là null")
    void shouldThrowException_whenJsonInputIsNull() {
        // Kiểm tra: parser phải từ chối đầu vào null ngay lập tức
        assertThrows(
            IllegalArgumentException.class,
            () -> transactionParser.parse(null),
            "Phải ném IllegalArgumentException khi rawJson là null"
        );
    }

    @Test
    @DisplayName("Nên ném IllegalArgumentException khi JSON đầu vào là chuỗi rỗng")
    void shouldThrowException_whenJsonInputIsEmpty() {
        // Kiểm tra: chuỗi rỗng không phải JSON hợp lệ
        assertThrows(
            IllegalArgumentException.class,
            () -> transactionParser.parse(""),
            "Phải ném IllegalArgumentException khi rawJson là chuỗi rỗng"
        );
    }

    @Test
    @DisplayName("Nên ném IllegalArgumentException khi JSON đầu vào chỉ chứa khoảng trắng")
    void shouldThrowException_whenJsonInputIsBlank() {
        // Kiểm tra: khoảng trắng đơn thuần không phải JSON hợp lệ
        assertThrows(
            IllegalArgumentException.class,
            () -> transactionParser.parse("   "),
            "Phải ném IllegalArgumentException khi rawJson chỉ là khoảng trắng"
        );
    }

    @Test
    @DisplayName("Nên ném IllegalArgumentException khi chuỗi đầu vào không phải JSON")
    void shouldThrowException_whenInputIsNotValidJson() {
        // Kiểm tra: chuỗi ngẫu nhiên không thể parse thành JSON
        assertThrows(
            IllegalArgumentException.class,
            () -> transactionParser.parse("not-valid-json-at-all"),
            "Phải ném IllegalArgumentException khi đầu vào không phải JSON hợp lệ"
        );
    }

    @Test
    @DisplayName("Nên ném IllegalArgumentException khi JSON là object thay vì array")
    void shouldThrowException_whenJsonRootIsObjectNotArray() {
        // Kiểm tra: API yêu cầu JSON array ở root level, không phải object
        String jsonObject = "{\"id\": \"TXN001\", \"amount\": 500000}";
        assertThrows(
            IllegalArgumentException.class,
            () -> transactionParser.parse(jsonObject),
            "Phải ném IllegalArgumentException khi root JSON không phải array"
        );
    }

    @Test
    @DisplayName("Nên trả về danh sách rỗng khi JSON là array rỗng")
    void shouldReturnEmptyList_whenJsonArrayIsEmpty() {
        // Kiểm tra: array rỗng hợp lệ, trả về List rỗng (không phải null)
        List<TransactionDTO> result = transactionParser.parse("[]");

        assertNotNull(result, "Kết quả không được là null");
        assertTrue(result.isEmpty(), "Kết quả phải là danh sách rỗng với JSON array rỗng");
    }

    // =========================================================================
    // NHÓM 2: Kiểm thử field 'id' không hợp lệ
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi id là chuỗi rỗng")
    void shouldSkipTransaction_whenIdIsEmptyString() {
        // Dữ liệu: id="" — vi phạm điều kiện isBlank()
        String json = "[{\"id\":\"\",\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có id rỗng phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi id là null trong JSON")
    void shouldSkipTransaction_whenIdIsJsonNull() {
        // Dữ liệu: id=null — JSON null ánh xạ thành null Java
        String json = "[{\"id\":null,\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có id null phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi thiếu key id hoàn toàn")
    void shouldSkipTransaction_whenIdKeyIsMissing() {
        // Dữ liệu: không có field "id" trong JSON object
        String json = "[{\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch thiếu key id phải bị bỏ qua");
    }

    // =========================================================================
    // NHÓM 3: Kiểm thử field 'amount' không hợp lệ
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi amount là chuỗi chữ không parse được")
    void shouldSkipTransaction_whenAmountIsNonNumericString() {
        // Dữ liệu: amount="abc" — không parse được thành BigDecimal
        String json = "[{\"id\":\"TXN001\",\"amount\":\"abc\",\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có amount không phải số phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi amount là số âm")
    void shouldSkipTransaction_whenAmountIsNegative() {
        // Dữ liệu: amount=-1500 — vi phạm điều kiện > 0
        String json = "[{\"id\":\"TXN001\",\"amount\":-1500,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có amount âm phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi amount bằng 0")
    void shouldSkipTransaction_whenAmountIsZero() {
        // Dữ liệu: amount=0 — vi phạm điều kiện strictly > 0
        String json = "[{\"id\":\"TXN001\",\"amount\":0,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có amount = 0 phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên chấp nhận giao dịch khi amount là chuỗi số hợp lệ")
    void shouldAcceptTransaction_whenAmountIsNumericString() {
        // Dữ liệu: amount="500000" dạng chuỗi — hợp lệ, parse được thành BigDecimal
        String json = "[{\"id\":\"TXN001\",\"amount\":\"500000\",\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertEquals(1, result.size(), "Giao dịch có amount là chuỗi số hợp lệ phải được chấp nhận");
        assertEquals(new BigDecimal("500000"), result.get(0).amount());
    }

    // =========================================================================
    // NHÓM 4: Kiểm thử field 'status' không hợp lệ
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi status là PENDING")
    void shouldSkipTransaction_whenStatusIsPending() {
        // Dữ liệu: status="PENDING" — không nằm trong whitelist SUCCESS/FAILED
        String json = "[{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"PENDING\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có status PENDING phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi status viết thường (không đúng case)")
    void shouldSkipTransaction_whenStatusIsLowerCase() {
        // Dữ liệu: status="success" — case-sensitive, không khớp "SUCCESS"
        String json = "[{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"success\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Kiểm tra case-sensitive: status 'success' không hợp lệ");
    }

    // =========================================================================
    // NHÓM 5: Kiểm thử field 'transactionDate' không hợp lệ
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi transactionDate sai định dạng")
    void shouldSkipTransaction_whenTransactionDateHasInvalidFormat() {
        // Dữ liệu: ngày dạng dd/MM/yyyy không phải ISO-8601
        String json = "[{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"15/01/2024\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có ngày sai định dạng phải bị bỏ qua");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch khi transactionDate là chuỗi vô nghĩa")
    void shouldSkipTransaction_whenTransactionDateIsGibberish() {
        // Dữ liệu: chuỗi hoàn toàn không phải ngày
        String json = "[{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"invalid-date\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertTrue(result.isEmpty(), "Giao dịch có ngày vô nghĩa phải bị bỏ qua");
    }

    // =========================================================================
    // NHÓM 6: Kiểm thử trường hợp hợp lệ (Happy Path)
    // =========================================================================

    @Test
    @DisplayName("Nên trả về DTO đúng khi giao dịch SUCCESS hợp lệ đầy đủ")
    void shouldReturnCorrectDto_whenValidSuccessTransaction() {
        // Dữ liệu: tất cả field đúng chuẩn, status SUCCESS
        String json = "[{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"SUCCESS\","
                    + "\"transactionDate\":\"2024-01-15T10:30:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        // Xác nhận: danh sách có đúng 1 phần tử
        assertEquals(1, result.size(), "Phải có đúng 1 giao dịch hợp lệ");

        // Xác nhận từng field của DTO được ánh xạ đúng
        TransactionDTO dto = result.get(0);
        assertEquals("TXN001", dto.id(), "id phải khớp");
        assertEquals(new BigDecimal("500000"), dto.amount(), "amount phải khớp");
        assertEquals("SUCCESS", dto.status(), "status phải khớp");
        assertEquals(LocalDateTime.of(2024, 1, 15, 10, 30, 0), dto.localDateTime(),
                     "localDateTime phải được parse đúng");
    }

    @Test
    @DisplayName("Nên trả về DTO đúng khi giao dịch FAILED hợp lệ")
    void shouldReturnCorrectDto_whenValidFailedTransaction() {
        // Dữ liệu: status FAILED cũng là giá trị hợp lệ
        String json = "[{\"id\":\"TXN002\",\"amount\":750000,\"status\":\"FAILED\","
                    + "\"transactionDate\":\"2024-01-15T13:00:00\"}]";

        List<TransactionDTO> result = transactionParser.parse(json);

        assertEquals(1, result.size(), "Giao dịch FAILED hợp lệ phải được chấp nhận");
        assertEquals("FAILED", result.get(0).status(), "status FAILED phải được giữ nguyên");
    }

    @Test
    @DisplayName("Nên trả về chỉ 1 DTO khi mix 1 hợp lệ và 2 lỗi trong cùng array")
    void shouldReturnOneDto_whenMixedValidAndInvalidTransactions() {
        // Dữ liệu: 3 phần tử — 1 hợp lệ, 1 có amount âm, 1 có status sai
        String json = "["
            + "{\"id\":\"TXN001\",\"amount\":500000,\"status\":\"SUCCESS\","
            +  "\"transactionDate\":\"2024-01-15T10:30:00\"},"
            + "{\"id\":\"TXN002\",\"amount\":-100,\"status\":\"SUCCESS\","
            +  "\"transactionDate\":\"2024-01-15T11:00:00\"},"
            + "{\"id\":\"TXN003\",\"amount\":300000,\"status\":\"PENDING\","
            +  "\"transactionDate\":\"2024-01-15T11:30:00\"}"
            + "]";

        List<TransactionDTO> result = transactionParser.parse(json);

        // Chỉ TXN001 hợp lệ — 2 dòng còn lại bị bỏ qua
        assertEquals(1, result.size(), "Chỉ 1 trong 3 giao dịch hợp lệ phải được giữ lại");
        assertEquals("TXN001", result.get(0).id(), "Giao dịch hợp lệ phải là TXN001");
    }
}
```

---

### File 2: LedgerBalanceCalculatorTest.java (AI Output)

```java
package com.securebank.ledger.service;

import com.securebank.ledger.model.Account;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/**
 * Bộ kiểm thử đơn vị cho class LedgerBalanceCalculator.
 *
 * Chiến lược kiểm thử: dùng Mockito mock Account để kiểm soát
 * chính xác giá trị trả về của từng getter, tách biệt logic
 * tính toán khỏi implementation của Account model.
 */
@ExtendWith(MockitoExtension.class)
@DisplayName("Kiểm thử LedgerBalanceCalculator — Tính tổng số dư chi nhánh")
class LedgerBalanceCalculatorTest {

    // Hằng số dùng chung trong các test — tránh magic string
    private static final String BRANCH_HN  = "HN";
    private static final String BRANCH_SG  = "SG";
    private static final String STATUS_ACTIVE   = "ACTIVE";
    private static final String STATUS_INACTIVE = "INACTIVE";

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    // =========================================================================
    // NHÓM 1: Kiểm thử đầu vào null hoặc rỗng
    // =========================================================================

    @Test
    @DisplayName("Nên trả về ZERO khi danh sách accounts là null")
    void shouldReturnZero_whenAccountListIsNull() {
        // Kiểm tra: phòng thủ chống NullPointerException ở đầu vào
        BigDecimal result = calculator.calculateBranchBalance(null, BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Phải trả về BigDecimal.ZERO khi danh sách null");
    }

    @Test
    @DisplayName("Nên trả về ZERO khi danh sách accounts rỗng")
    void shouldReturnZero_whenAccountListIsEmpty() {
        // Kiểm tra: danh sách rỗng không có gì để tính
        BigDecimal result = calculator.calculateBranchBalance(
            Collections.emptyList(), BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Phải trả về BigDecimal.ZERO khi danh sách rỗng");
    }

    // =========================================================================
    // NHÓM 2: Kiểm thử phần tử null trong danh sách
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua phần tử null trong danh sách và tính account hợp lệ")
    void shouldSkipNullElements_andCalculateValidAccounts() {
        // Tạo mock account hợp lệ
        Account validAccount = mock(Account.class);
        when(validAccount.getBranch()).thenReturn(BRANCH_HN);
        when(validAccount.getStatus()).thenReturn(STATUS_ACTIVE);
        when(validAccount.getBalance()).thenReturn(new BigDecimal("300000"));

        // Danh sách: null, account hợp lệ, null
        List<Account> accounts = Arrays.asList(null, validAccount, null);

        BigDecimal result = calculator.calculateBranchBalance(accounts, BRANCH_HN, false);

        // Chỉ account hợp lệ được tính
        assertEquals(new BigDecimal("300000"), result,
            "Phần tử null phải bị bỏ qua, chỉ tính account hợp lệ");
    }

    // =========================================================================
    // NHÓM 3: Kiểm thử điều kiện balance
    // =========================================================================

    @Test
    @DisplayName("Nên trả về ZERO khi tất cả account có balance âm")
    void shouldReturnZero_whenAllAccountsHaveNegativeBalance() {
        // Tạo account với balance âm — không nên được cộng vào tổng
        Account accountWithNegativeBalance = mock(Account.class);
        when(accountWithNegativeBalance.getBranch()).thenReturn(BRANCH_HN);
        when(accountWithNegativeBalance.getStatus()).thenReturn(STATUS_ACTIVE);
        when(accountWithNegativeBalance.getBalance()).thenReturn(new BigDecimal("-500000"));

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(accountWithNegativeBalance), BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Account có balance âm không được cộng vào tổng");
    }

    @Test
    @DisplayName("Nên trả về ZERO khi tất cả account có balance bằng 0")
    void shouldReturnZero_whenAllAccountsHaveZeroBalance() {
        // Kiểm tra: điều kiện strictly > 0, bằng 0 không được tính
        Account accountWithZeroBalance = mock(Account.class);
        when(accountWithZeroBalance.getBranch()).thenReturn(BRANCH_HN);
        when(accountWithZeroBalance.getStatus()).thenReturn(STATUS_ACTIVE);
        when(accountWithZeroBalance.getBalance()).thenReturn(BigDecimal.ZERO);

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(accountWithZeroBalance), BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Account có balance = 0 không được tính vào tổng");
    }

    @Test
    @DisplayName("Nên trả về ZERO khi account có balance null")
    void shouldReturnZero_whenAccountBalanceIsNull() {
        // Kiểm tra: null-safe check trước khi compareTo()
        Account accountWithNullBalance = mock(Account.class);
        when(accountWithNullBalance.getBranch()).thenReturn(BRANCH_HN);
        when(accountWithNullBalance.getStatus()).thenReturn(STATUS_ACTIVE);
        when(accountWithNullBalance.getBalance()).thenReturn(null);

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(accountWithNullBalance), BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Account có balance null không gây NullPointerException và trả về ZERO");
    }

    // =========================================================================
    // NHÓM 4: Kiểm thử lọc theo chi nhánh
    // =========================================================================

    @Test
    @DisplayName("Nên bỏ qua account thuộc chi nhánh khác")
    void shouldSkipAccounts_whenBranchDoesNotMatch() {
        // Tạo account thuộc chi nhánh SG, nhưng filter theo HN
        Account accountInWrongBranch = mock(Account.class);
        when(accountInWrongBranch.getBranch()).thenReturn(BRANCH_SG);

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(accountInWrongBranch), BRANCH_HN, false);

        assertEquals(BigDecimal.ZERO, result,
            "Account thuộc chi nhánh khác không được tính");
    }

    @Test
    @DisplayName("Nên trả về ZERO khi branchCode là null (không khớp với bất kỳ account nào)")
    void shouldReturnZero_whenBranchCodeIsNull() {
        // Tạo account với branch cụ thể, nhưng filter branchCode = null
        Account account = mock(Account.class);
        when(account.getBranch()).thenReturn(BRANCH_HN);
        when(account.getBalance()).thenReturn(new BigDecimal("500000"));

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(account), null, false);

        assertEquals(BigDecimal.ZERO, result,
            "branchCode null không match với bất kỳ branch nào, kết quả phải ZERO");
    }

    // =========================================================================
    // NHÓM 5: Kiểm thử bộ lọc activeOnly
    // =========================================================================

    @Test
    @DisplayName("Nên tính account ACTIVE khi activeOnly = true")
    void shouldIncludeActiveAccount_whenActiveOnlyIsTrue() {
        // Tạo account đang ACTIVE với balance dương — phải được tính
        Account activeAccount = mock(Account.class);
        when(activeAccount.getBranch()).thenReturn(BRANCH_HN);
        when(activeAccount.getStatus()).thenReturn(STATUS_ACTIVE);
        when(activeAccount.getBalance()).thenReturn(new BigDecimal("400000"));

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(activeAccount), BRANCH_HN, true);

        assertEquals(new BigDecimal("400000"), result,
            "Account ACTIVE có balance dương phải được tính khi activeOnly=true");
    }

    @Test
    @DisplayName("Nên bỏ qua account INACTIVE khi activeOnly = true")
    void shouldExcludeInactiveAccount_whenActiveOnlyIsTrue() {
        // Tạo account INACTIVE với balance dương — phải bị bỏ qua khi activeOnly=true
        Account inactiveAccount = mock(Account.class);
        when(inactiveAccount.getBranch()).thenReturn(BRANCH_HN);
        when(inactiveAccount.getStatus()).thenReturn(STATUS_INACTIVE);
        when(inactiveAccount.getBalance()).thenReturn(new BigDecimal("200000"));

        BigDecimal result = calculator.calculateBranchBalance(
            List.of(inactiveAccount), BRANCH_HN, true);

        assertEquals(BigDecimal.ZERO, result,
            "Account INACTIVE phải bị bỏ qua khi activeOnly=true");
    }

    @Test
    @DisplayName("Nên tính cả ACTIVE và INACTIVE khi activeOnly = false")
    void shouldIncludeBothStatuses_whenActiveOnlyIsFalse() {
        // activeOnly=false: bao gồm tất cả account bất kể status
        Account activeAccount = mock(Account.class);
        when(activeAccount.getBranch()).thenReturn(BRANCH_HN);
        when(activeAccount.getStatus()).thenReturn(STATUS_ACTIVE);
        when(activeAccount.getBalance()).thenReturn(new BigDecimal("300000"));

        Account inactiveAccount = mock(Account.class);
        when(inactiveAccount.getBranch()).thenReturn(BRANCH_HN);
        when(inactiveAccount.getStatus()).thenReturn(STATUS_INACTIVE);
        when(inactiveAccount.getBalance()).thenReturn(new BigDecimal("200000"));

        BigDecimal result = calculator.calculateBranchBalance(
            Arrays.asList(activeAccount, inactiveAccount), BRANCH_HN, false);

        // Kỳ vọng: 300000 + 200000 = 500000
        assertEquals(new BigDecimal("500000"), result,
            "Khi activeOnly=false, cả ACTIVE lẫn INACTIVE đều được tính");
    }

    // =========================================================================
    // NHÓM 6: Kiểm thử tính đúng đắn của phép tính tổng
    // =========================================================================

    @Test
    @DisplayName("Nên tính đúng tổng khi có nhiều account hợp lệ")
    void shouldCalculateCorrectTotal_whenMultipleValidAccounts() {
        // Tạo 3 account hợp lệ với balance khác nhau
        Account account1 = mock(Account.class);
        when(account1.getBranch()).thenReturn(BRANCH_HN);
        when(account1.getStatus()).thenReturn(STATUS_ACTIVE);
        when(account1.getBalance()).thenReturn(new BigDecimal("100000"));

        Account account2 = mock(Account.class);
        when(account2.getBranch()).thenReturn(BRANCH_HN);
        when(account2.getStatus()).thenReturn(STATUS_ACTIVE);
        when(account2.getBalance()).thenReturn(new BigDecimal("250000"));

        Account account3 = mock(Account.class);
        when(account3.getBranch()).thenReturn(BRANCH_HN);
        when(account3.getStatus()).thenReturn(STATUS_ACTIVE);
        when(account3.getBalance()).thenReturn(new BigDecimal("150000"));

        BigDecimal result = calculator.calculateBranchBalance(
            Arrays.asList(account1, account2, account3), BRANCH_HN, false);

        // Kỳ vọng: 100000 + 250000 + 150000 = 500000
        assertEquals(new BigDecimal("500000"), result,
            "Tổng phải bằng 500000 = 100000 + 250000 + 150000");
    }

    @Test
    @DisplayName("Nên chỉ tính đúng account hợp lệ trong danh sách mix nhiều loại lỗi")
    void shouldCalculateOnlyValidAccounts_whenMixedListProvided() {
        // Account hợp lệ: chi nhánh HN, ACTIVE, balance dương
        Account validAccount = mock(Account.class);
        when(validAccount.getBranch()).thenReturn(BRANCH_HN);
        when(validAccount.getStatus()).thenReturn(STATUS_ACTIVE);
        when(validAccount.getBalance()).thenReturn(new BigDecimal("600000"));

        // Account sai chi nhánh
        Account wrongBranchAccount = mock(Account.class);
        when(wrongBranchAccount.getBranch()).thenReturn(BRANCH_SG);

        // Account có balance âm
        Account negativeBalanceAccount = mock(Account.class);
        when(negativeBalanceAccount.getBranch()).thenReturn(BRANCH_HN);
        when(negativeBalanceAccount.getStatus()).thenReturn(STATUS_ACTIVE);
        when(negativeBalanceAccount.getBalance()).thenReturn(new BigDecimal("-100000"));

        // Account INACTIVE khi activeOnly=true
        Account inactiveAccount = mock(Account.class);
        when(inactiveAccount.getBranch()).thenReturn(BRANCH_HN);
        when(inactiveAccount.getStatus()).thenReturn(STATUS_INACTIVE);
        when(inactiveAccount.getBalance()).thenReturn(new BigDecimal("400000"));

        // Danh sách: null + 4 loại account khác nhau
        List<Account> mixedList = Arrays.asList(
            null,
            validAccount,
            wrongBranchAccount,
            negativeBalanceAccount,
            inactiveAccount
        );

        // activeOnly=true: chỉ validAccount thỏa mãn mọi điều kiện
        BigDecimal result = calculator.calculateBranchBalance(mixedList, BRANCH_HN, true);

        assertEquals(new BigDecimal("600000"), result,
            "Trong danh sách mix, chỉ account hợp lệ duy nhất được tính");
    }
}
```

---

## Tóm tắt bao phủ kiểm thử (Test Coverage Summary)

### TransactionParser — 15 test cases

| Nhóm | So kịch ban | Bao phu |
|---|---|---|
| Đầu vào cấp JSON | 5 | null, blank, sai cú pháp, object thay array, array rỗng |
| Field id | 3 | rỗng, null, thiếu key |
| Field amount | 4 | chữ không parse, âm, bằng 0, chuỗi số hợp lệ |
| Field status | 2 | PENDING, chữ thường |
| Field transactionDate | 2 | sai format, vô nghĩa |
| Happy path | 3 | SUCCESS, FAILED, mix |

### LedgerBalanceCalculator — 13 test cases

| Nhóm | So kịch ban | Bao phu |
|---|---|---|
| Đầu vào null/rỗng | 2 | null, empty list |
| Phần tử null | 1 | null trong danh sách |
| Điều kiện balance | 3 | âm, bằng 0, null |
| Lọc chi nhánh | 2 | sai nhánh, branchCode null |
| Bộ lọc activeOnly | 3 | ACTIVE + true, INACTIVE + true, false |
| Tính tổng | 2 | nhiều account, mix đủ loại |
