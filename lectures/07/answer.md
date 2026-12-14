# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E7ZPUJXHBU33"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
```

- 気づき・疑問： 面白いです。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- **確認時刻**：[日志输出的时间戳，例：2026-12-14T04:50:12.345Z]
- **使用モデル**：`us.amazon.nova-lite-v1:0`（`Using model:` および `terraform output model_id` で確認）
- **トークン数**：入力 `[inputTokens 的数字]` tokens / 出力 `[outputTokens 的数字]` tokens（ログの `usage` より）
- **実行時間**：`[Duration 的数字]` ms（ログの `REPORT` 行より）
- **未ログイン時の API 結果（`curl` 1 行目）**：`HTTP/2 401`（または `HTTP/1.1 401 Unauthorized`）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- **画面の URL（CloudFront：`https://d1h2ottqzhw6ah.cloudfront.net/`）**：URL を知っている人であれば誰でもアクセス可能（静的ファイルの閲覧のみ）。
- **サインアップ（Cognito User Pool）**：セルフサインアップが有効なため、有効なメールアドレスを持ち確認コードを受信できる人であれば誰でも新規登録可能。
- **API（API Gateway + Cognito Authorizer）**：Cognito で認証済みで、有効な JWT（ID トークン）を `Authorization` ヘッダに付与した利用者のみ実行可能。
- **ログインしないとできないこと**：認証トークンを取得できないため、API Gateway のオーソライザーで拒否され（`401 Unauthorized`）、チャットメッセージの送信や Bedrock による回答生成が一切できない。
- AI ツールを使った箇所と、自分で確かめた範囲：
- **利用量の前提**：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回/月**
- **1 回あたりのトークン数**（STEP 5 ログ `usage` より）：入力 `[T_in]` tokens / 出力 `[T_out]` tokens（※会話を継続すると過去の履歴も入力に含まれるため、実運用では入力トークンがさらに増加する）
- **単価（`us-east-1`・Amazon Nova Lite）**：入力 $0.06 / 1M tokens、出力 $0.24 / 1M tokens
- **推論の月額計算（無料利用枠控除前）**：
  $$\text{月額} = 20,000 \times \left( [T_{\text{in}}] \times \frac{0.06}{1,000,000} + [T_{\text{out}}] \times \frac{0.24}{1,000,000} \right) = \mathbf{\$[計算結果]}$$
- **その他リソースの課金について**：上記に加えて、Lambda（リクエスト数・実行時間）、API Gateway（リクエスト数）、CloudFront（データ転送量・リクエスト数）、S3（ストレージ容量・リクエスト数）、CloudWatch Logs（ログ取り込み・保存容量）にも利用量に応じた従量課金が発生する（各サービスの AWS 無料利用枠を超過した分が課金対象）。
- 気づき・疑問：なし

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
