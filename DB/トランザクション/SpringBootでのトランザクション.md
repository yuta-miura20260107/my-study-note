# SpringBootでのトランザクション

## @Transactional

@Transactionalアノテーションを使うと、メソッド全体でトランザクションを持つことができる。

例外が発生した場合は自動でロールバックする。

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BankAccountService {

    @Autowired
    private BankAccountRepository bankAccountRepository;

    @Transactional
    public void transferMoney(String senderAccountNumber, String receiverAccountNumber, double amount) {
        BankAccount sender = bankAccountRepository.findByAccountNumber(senderAccountNumber)
                .orElseThrow(() -> new RuntimeException("送金元の口座が見つかりません。"));

        BankAccount receiver = bankAccountRepository.findByAccountNumber(receiverAccountNumber)
                .orElseThrow(() -> new RuntimeException("送金先の口座が見つかりません。"));

        if (sender.getBalance() < amount) {
            throw new IllegalArgumentException("送金元の口座の残高が不足しています。");
        }

        sender.setBalance(sender.getBalance() - amount);
        bankAccountRepository.save(sender);

        receiver.setBalance(receiver.getBalance() + amount);
        bankAccountRepository.save(receiver);
    }
}
```