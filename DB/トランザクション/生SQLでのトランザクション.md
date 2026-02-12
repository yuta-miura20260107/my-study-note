# トランザクション作成方法

生のSQL文だとこんな感じ

```SQL
-- トランザクション開始文
BEGIN;

  -- Aさんの口座から1万円をマイナス
  UPDATE bank_account SET balance = balance - 10000
  WHERE account_number = 1234567;

  -- Bさんの口座に1万円をプラス
  UPDATE bank_account SET balance = balance + 10000
  WHERE account_number = 7654321;

-- トランザクション終了文
COMMIT;
```

## BEGIN

トランザクション処理の開始。

## COMMIT

トランザクション確定の処理

## ROLLBACK

トランザクション失敗時にBEGIN後の処理を破棄する。

アプリケーション側から操作するためにエンジニアが自分で記述することもできる。

