# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：E3AHLGCZK6PIO
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T08:17:02.666000+00:00 2026/12/01/[$LATEST]aae459d37c4e4a74bad3c6cd5485f8f5 Using model: us.amazon.nova-lite-v1:0
2026-12-01T08:17:03.840000+00:00 2026/12/01/[$LATEST]aae459d37c4e4a74bad3c6cd5485f8f5 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがあれば、遠慮なく教えてくださいね。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T08:17:03.847000+00:00 2026/12/01/[$LATEST]aae459d37c4e4a74bad3c6cd5485f8f5 REPORT RequestId: e3934124-e921-4fb8-bf75-3f9255bc0ad6	Duration: 2986.47 ms	Billed Duration: 3331 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 343.75 ms
```

- 気づき・疑問：Codespaces に SSH で入れなかったため、手元の Windows（Git Bash）に Terraform を入れて実行した。Git Bash では `/aws/lambda/...` がパス変換されて `aws logs tail` が失敗したので、`MSYS_NO_PATHCONV=1` を付けて回避した。Bedrock は自分のアカウントで呼べており、共有の Bedrock への切り替え（`Switching` の行）は出なかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5（SSO ログイン、state バケット作成、plan の確認、apply、ログイン・質問・401・ログの確認）を行い、基礎の 4 項目を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-01 08:17:02 UTC に画面から「こんにちは」と送信。モデルは `us.amazon.nova-lite-v1:0`、トークン数は入力 2・出力 34（計 36）、`stopReason` は `end_turn`。Lambda の実行時間は 2,986 ms（課金 3,331 ms、コールドスタートの Init 344 ms を含む）、メモリ使用量は 90 MB / 128 MB。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、チャットの API は API Gateway の Cognito オーソライザーがトークンを確かめるため、ログインしないと 401 になる（`curl` で確認）。サインアップは無効で、ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。S3 は一般公開をブロックし、CloudFront の OAC 経由でだけ読める。
  - 構成（`terraform state list` より）：画面の配信＝`aws_cloudfront_distribution.website`／画面ファイルの保存＝`aws_s3_bucket.website` と `aws_s3_object.*`／認証＝`aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`／API の入口＝`aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_authorizer.cognito`・`aws_api_gateway_stage.prod` ほか／アプリの処理＝`aws_lambda_function.chat`／回答の生成＝`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ権限）と環境変数 `MODEL_ID`／ログ＝`aws_cloudwatch_log_group.chat_lambda`。
  - 月額試算（推論のみ、無料枠を引く前）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。単価は AWS Price List API で確認した Nova Lite（us-east-1、オンデマンド）の入力 $0.00006／1K トークン、出力 $0.00024／1K トークン。
    - ログの実測（入力 2・出力 34）のまま：20,000 ×（2 × 0.00006 ＋ 34 × 0.00024）/ 1,000 ≒ **$0.17／月**。
    - 実際は会話の履歴が入力に積み上がるので、入力 500・出力 300 を仮定すると：20,000 ×（500 × 0.00006 ＋ 300 × 0.00024）/ 1,000 ＝ **$2.04／月**。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金はこの試算に含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行、plan からの Lambda ブロックとログの抜き出し、answer.md の下書きは Claude Code に任せた。SSO の承認、画面へのログインと質問は自分で行い、plan の件数（36 add・0 destroy）、Bedrock の権限、401 の応答、ログのモデル名とトークン数は出力を見て確かめた。
- 気づき・疑問：1 回の質問のトークン数は少なく、推論の費用は会話の長さで大きく変わる。初回ログインでは仮パスワードの入力がうまくいかず、`admin-set-user-password` で設定し直した。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` で 36 件の削除を確かめ、保存した計画を `terraform apply destroy.tfplan` で適用したため、表示は `Apply complete!` になった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（AWS CLI で Lambda・CloudFront・API Gateway・Cognito・S3・CloudWatch Logs に残りが 0 件であることも確認した）
