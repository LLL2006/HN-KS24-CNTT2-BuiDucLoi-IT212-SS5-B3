Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn code ban đầu tuy “chạy được” nhưng ở môi trường Production của hệ thống ngân hàng hoặc FinTech sẽ có nhiều rủi ro nghiêm trọng.

1. Thiếu Transaction Management → Mất tính Atomicity

Mã hiện tại:

accountRepository.save(from);
accountRepository.save(to);

Giả sử xảy ra tình huống:

Trừ tiền tài khoản A thành công:
accountRepository.save(from);
Hệ thống lỗi tại:
accountRepository.save(to);

Kết quả:

A bị trừ tiền
B không nhận tiền

Tiền bị "mất" khỏi hệ thống.

Vi phạm tính:

ACID → Atomicity
2. Không kiểm tra null

Hiện tại:

Account from =
accountRepository.findById(fromAccountId)
.orElse(null);

Nếu tài khoản không tồn tại:

from == null

sau đó:

from.setBalance(...)

sẽ gây:

NullPointerException
3. Không kiểm tra dữ liệu đầu vào

Đoạn code không kiểm tra:

số tiền âm
số tiền bằng 0
tài khoản giống nhau
tài khoản tồn tại
số dư đủ hay không

Ví dụ:

transfer(1,2,-1000000)

Kết quả:

A được cộng tiền
B bị trừ tiền

Logic bị đảo ngược.

4. Không kiểm tra số dư khả dụng

Ví dụ:

Tài khoản A: 500.000
Chuyển: 2.000.000

Hiện tại:

from.setBalance(
from.getBalance()-amount
);

Kết quả:

Balance = -1.500.000

Cho phép số dư âm ngoài ý muốn.

5. Không xử lý Exception

Nếu database:

timeout
mất kết nối
deadlock

thì hệ thống không có:

try-catch

hoặc exception tùy chỉnh.

Khó kiểm soát lỗi nghiệp vụ.

6. Không có Logging

Hiện tại hoàn toàn không có:

log.info()
log.error()

Hậu quả:

khó truy vết lỗi
khó audit
khó điều tra giao dịch

Trong hệ thống tài chính đây là lỗi nghiêm trọng.

Vòng 1 — Prompt cải tiến Robustness

Bạn hãy đóng vai trò Java Backend Developer.

Nhiệm vụ:

Cải tiến đoạn code chuyển tiền dưới đây để tăng độ an toàn (Robustness).

Mã nguồn hiện tại:

public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(
            Long fromAccountId,
            Long toAccountId,
            double amount) {

        Account from =
            accountRepository
            .findById(fromAccountId)
            .orElse(null);

        Account to =
            accountRepository
            .findById(toAccountId)
            .orElse(null);

        from.setBalance(
            from.getBalance()-amount
        );

        to.setBalance(
            to.getBalance()+amount
        );

        accountRepository.save(from);

        accountRepository.save(to);
    }
}

Yêu cầu:

Kiểm tra account null.
Kiểm tra amount >0.
Kiểm tra đủ số dư.
Tạo Custom Exception:
AccountNotFoundException
InvalidAmountException
InsufficientBalanceException
Không thay đổi logic nghiệp vụ.
Vòng 2 — Prompt cải tiến Maintainability / Clean Code

Bạn hãy tiếp tục cải tiến code ở vòng trước.

Yêu cầu:

Thêm:
@Transactional

để đảm bảo tính ACID.

Sử dụng:
Lombok
@Slf4j
@RequiredArgsConstructor
Ghi log:
Bắt đầu giao dịch
Thành công
Lỗi

Ví dụ:

log.info(...)
log.error(...)
Đảm bảo rollback khi có exception.
Áp dụng Clean Code.
Vòng 3 — Prompt Context-specific Tuning

Bạn hãy tiếp tục cải tiến code ở vòng trước.

Yêu cầu:

Trả về:
TransactionResult

gồm:

boolean success
String message
Long fromAccountId
Long toAccountId
double amount
LocalDateTime transactionTime
Viết JUnit Test cho trường hợp:
Không đủ số dư
Sử dụng:
JUnit 5
Mockito
Test phải xác minh:
Exception đúng
Repository save không được gọi
Mã nguồn Java tối ưu hoàn chỉnh
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            double amount) {

        log.info(
                "Transfer start: {} -> {} amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        if(amount<=0){
            throw new InvalidAmountException(
                    "Amount must be >0"
            );
        }

        Account from=
                accountRepository
                .findById(fromAccountId)
                .orElseThrow(
                        ()->new AccountNotFoundException(
                                "Sender not found"
                        )
                );

        Account to=
                accountRepository
                .findById(toAccountId)
                .orElseThrow(
                        ()->new AccountNotFoundException(
                                "Receiver not found"
                        )
                );

        if(from.getBalance()<amount){

            log.error(
                    "Insufficient balance account={}",
                    fromAccountId
            );

            throw new InsufficientBalanceException(
                    "Not enough balance"
            );
        }

        from.setBalance(
                from.getBalance()-amount
        );

        to.setBalance(
                to.getBalance()+amount
        );

        accountRepository.save(from);
        accountRepository.save(to);

        log.info(
                "Transfer success"
        );

        return new TransactionResult(
                true,
                "Success",
                fromAccountId,
                toAccountId,
                amount,
                LocalDateTime.now()
        );
    }
}
import lombok.AllArgsConstructor;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@AllArgsConstructor
public class TransactionResult {

    private boolean success;

    private String message;

    private Long fromAccountId;

    private Long toAccountId;

    private double amount;

    private LocalDateTime transactionTime;

}
JUnit Test
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void shouldThrowExceptionWhenBalanceInsufficient(){

        Account from=new Account();
        from.setBalance(1000);

        Account to=new Account();
        to.setBalance(5000);

        when(
                accountRepository.findById(1L)
        ).thenReturn(
                Optional.of(from)
        );

        when(
                accountRepository.findById(2L)
        ).thenReturn(
                Optional.of(to)
        );

        assertThrows(
                InsufficientBalanceException.class,
                ()->accountService.transfer(
                        1L,
                        2L,
                        5000
                )
        );

        verify(
                accountRepository,
                never()
        ).save(any());
    }
}