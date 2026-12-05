# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、aws_lambda_function.chat のブロック：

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の cloudfront_distribution_id：
  E3PGY5DCA6J8UG

- STEP 5 のログイン前の API の結果：
  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-05T04:02:33.613000+00:00 2026/12/05/[$LATEST]a64798988257491aa5f8d487724c7985 Using model: us.amazon.nova-lite-v1:0
2026-12-05T04:02:34.480000+00:00 2026/12/05/[$LATEST]a64798988257491aa5f8d487724c7985 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングは、インターネットを通じてコンピューターリソース（計算能力、ストレージ、ソフトウェアなど）を提供するサービスです。ユーザーは、必要なリソースをオンデマンドで利用でき、物理的なハードウェアを所有する必要がありません。これにより、柔軟性、スケーラビリティ、コスト効率が向上します。"}], "role": "assistant"}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 85, "totalTokens": 103, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T04:02:34.483000+00:00 2026/12/05/[$LATEST]a64798988257491aa5f8d487724c7985 REPORT RequestId: ca8799bc-6fc2-4b42-955c-05ed2d032d1f Duration: 2606.03 ms Billed Duration: 2941 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 334.57 ms
```

- 気づき・疑問：
  Terraformを利用することで、複数のAWSサービスをまとめて
  構築できることを学んだ。
  初回ログイン時に認証エラーが発生したが、
  AWS CLIで仮パスワードを再発行することで解決できた。

## 宿題

- どこまで進んだか：基礎

- やったこと：
  AWSへのSSO認証、S3バケットの作成、フロントエンドの
  ビルド、Terraformによるデプロイ、認証と回答の確認、
  CloudWatchのログ確認、月額費用の試算を行った。

- 基礎の記録：

  ### 動作

  2026年12月5日13時02分頃（日本時間）に、
  クラウドコンピューティングについて質問し、
  正常に回答が返ることを確認した。

  - モデル：us.amazon.nova-lite-v1:0
  - 入力：18トークン
  - 出力：85トークン
  - 合計：103トークン
  - Lambda実行時間：2606.03 ms
  - 課金対象実行時間：2941 ms
  - 最大使用メモリ：90 MB
  - 終了理由：end_turn

  ### 公開範囲

  CloudFrontの画面自体はインターネットからアクセスできる。
  ただし、チャットの利用にはCognitoによる認証が必要であり、
  管理者が登録したユーザーのみログインできる構成である。
  一般利用者による新規登録は禁止されている。
  未認証でAPIを呼び出したところ、HTTP 401が返った。
  S3バケットへの直接の一般公開も禁止されている。

  ### 構成

  | AWSサービス | リソース・役割 |
  |---|---|
  | CloudFront | aws_cloudfront_distribution.website：画面配信 |
  | S3 | aws_s3_bucket.website：画面ファイル保存 |
  | Cognito | aws_cognito_user_pool.chatbot：認証 |
  | API Gateway | aws_api_gateway_rest_api.chatbot：API受付 |
  | Lambda | aws_lambda_function.chat：アプリ処理 |
  | Bedrock | Nova Lite：回答生成 |
  | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda：ログ管理 |
  | IAM | aws_iam_role.chat_lambda：実行権限 |

  ### 月額試算

  利用者100人、1日10回、月20日利用すると仮定する。

  月間質問数：100 × 10 × 20 = 20,000回

  Amazon Nova Liteの単価（100万トークンあたり）：
  - 入力：0.06 USD
  - 出力：0.24 USD

  入力費用：20,000 × 18 ÷ 1,000,000 × 0.06 = 0.0216 USD

  出力費用：20,000 × 85 ÷ 1,000,000 × 0.24 = 0.408 USD

  合計：0.4296 USD/月

  無料枠適用前の推論費用であり、その他のAWSサービスの
  費用は含まない。会話履歴が増えると入力費用も増加する。

  参考：
  https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用して、演習手順の理解、コマンドの確認、
  認証エラーの対処、ログの分析、費用試算、
  解答ファイルの整理を行った。
  AWSへのログイン、コマンドの実行、planとapplyの結果、
  チャットへのログイン、回答、HTTP 401、
  CloudWatchのログは自分で確認した。

- 気づき・疑問：
  AIアプリは回答を生成するだけでなく、認証、権限管理、
  ログ監視、費用管理まで考慮する必要があると学んだ。
  IaCによる構成管理や、変更計画の事前確認は、
  今後の業務システム開発や最終課題にも活用したい。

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

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  削除完了バケット simplechat-tfstate-454092862709-us-east-1 を削除しました。
