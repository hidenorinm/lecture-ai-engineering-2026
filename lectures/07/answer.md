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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3GZS5QSALQUBM`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。`--filter-pattern` に `?Switching` を加えた）：

```text
2026-12-06T12:47:22.522000+00:00 2026/12/06/[$LATEST]125c98edc1fb48b79821bcb269ec7d4e Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:47:24.811000+00:00 2026/12/06/[$LATEST]125c98edc1fb48b79821bcb269ec7d4e Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-06T12:47:26.068000+00:00 2026/12/06/[$LATEST]125c98edc1fb48b79821bcb269ec7d4e Bedrock response: {"output": {"message": {"content": [{"text": "クラウドは、インターネットを通じて共有されるリソースやサービスを利用するシステムや技術のことを指します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 27, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T12:47:26.082000+00:00 2026/12/06/[$LATEST]125c98edc1fb48b79821bcb269ec7d4e REPORT RequestId: be7c67a2-4a93-4214-a709-89d7a4d3f069    Duration: 5396.87 ms    Billed Duration: 5734 ms        Memory Size: 128 MB     Max Memory Used: 92 MB      Init Duration: 337.10 ms
```

- 気づき・疑問：
  - 自分のアカウントの Bedrock は1日のトークン数の枠が 0 で、`aws bedrock-runtime converse` が `ThrottlingException`（Too many tokens per day）になった。アプリの Lambda は約 2.3 秒後に共有の Bedrock へ切り替えて回答した。初回の Duration 約5秒のうち、約2秒は自分のアカウントでの失敗と再試行にかかっていた
  - ログインせずに呼ぶと、API Gateway が Cognito のトークンを確かめて 401 を返し、Lambda は呼ばれなかった。応答ヘッダーに CloudFront（`x-amz-cf-pop: SIN2`）が出たが、画面用に作った CloudFront ではなく、API Gateway のエッジ最適化のエンドポイントが経由するもの
  - plan で公開範囲を確かめられた：API の POST は `COGNITO_USER_POOLS`、サインアップは管理者だけ、画面の S3 は一般公開を禁止し、CloudFront からの読み取りだけを許可。
  - 同期応答の上限は、API Gateway の統合が 29 秒、Lambda が 30 秒。生成が長い質問ではこの上限に当たりうる

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装（発展1・発展2 は見送り）
- やったこと：演習の STEP 1〜5 で初回デプロイを行い、Lambda のログ・plan・`terraform state list` で、動作・公開範囲・構成を確かめた。STEP 5 のトークン数と料金ページの単価から、推論の月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-06 21:47（日本時間）に画面から「クラウドとは何ですか？一文で」と質問し、回答が返った。Lambda のログでは、モデル `us.amazon.nova-lite-v1:0`、入力 11／出力 27 トークン（`stopReason: end_turn`）、実行時間 約 5.4 秒（`Duration: 5396.87 ms`。初回の起動 `Init Duration: 337.10 ms` は別）、メモリ 92/128 MB。自分のアカウントの Bedrock は 1 日のトークン数の枠が 0 のため、Lambda は共有の Bedrock に切り替えて回答していた（ログの `Switching` の行）
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば、ログイン画面までは誰でも開ける。画面ファイルの S3 は一般公開を禁止し（`aws_s3_bucket_public_access_block`）、CloudFront からの読み取りだけを許可している（`aws_s3_bucket_policy`・`aws_cloudfront_origin_access_control`）
    - API：Cognito のトークンがない呼び出しは、API Gateway の Cognito オーソライザーが 401 で止める（STEP 5 の `curl`。Lambda は呼ばれず、ログにも出ない）
    - サインアップ：できない（`allow_admin_create_user_only = true`。画面に Create Account のタブもない）。ログインできるのは `terraform.tfvars` の `allowed_emails` に書いたアドレス（自分 1 人）だけ
    - ログインしないとできないこと：質問を送ること（API の呼び出し）と、回答を受け取ること
  - 構成（`terraform state list` で確認。作ったリソースは 36 個）：

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend`（JS・CSS） |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod`、`aws_api_gateway_deployment.chatbot` ほか CORS 用の OPTIONS・エラー応答（計 17 個） |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
| 回答の生成 | Bedrock はリソースとして作らない。Lambda の実行ロール `aws_iam_role.chat_lambda` に呼び出しの権限（`aws_iam_role_policy.chat_lambda_bedrock`）を付け、モデル ID を環境変数 `MODEL_ID` で渡す |
| ログ | `aws_cloudwatch_log_group.chat_lambda`（保存期間 7 日）、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限） |

  - 月額試算（推論だけ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。1 回あたり入力 11・出力 27 トークン（STEP 5 の `usage` の実測。会話の履歴なし）
    - 単価：Amazon Nova Lite（米国東部・Standard）入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン（Amazon Nova の料金ページの「地理的クロスリージョン推論およびリージョン内」の表で確認）
    - 計算：20,000 ×（11 × 0.06 ＋ 27 × 0.24）÷ 1,000,000 ≒ 0.14 ドル／月
    - 会話を続けると、それまでの会話も毎回の入力に含まれる。仮に 1 回あたり入力 1,000・出力 500 トークンになると、20,000 ×（1,000 × 0.06 ＋ 500 × 0.24）÷ 1,000,000 = 3.6 ドル／月
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と無料利用枠の条件は、この試算に含めていない
- AI ツールを使った箇所と、自分で確かめた範囲：Claude（チャット）で、手順の確認、plan・ログ・`terraform state list` の読み解き、構成の対応表・月額試算の計算・気づきの下書き、answer.md への記入用スクリプトを作った。コマンドの実行と結果の確認、画面でのログインと質問、料金ページでの単価の確認、気づきの文面は自分で行った
- 気づき・疑問：
  - Bedrock は作るものではなく、権限とモデル ID を渡して「使う」だけのマネージドな推論 API。モデルを変えるのも環境変数 1 つで済む
  - 推論の費用は、この使い方なら月 0.14 ドル程度と小さい。費用を左右するのは質問数よりも、会話の履歴や資料で 1 回あたりの入力が増えること
  - 36 個のうち 17 個が API Gateway で、CORS（OPTIONS・エラー応答のヘッダー）のためのリソースが多い。手作業で作ると漏れやすい部分を、コードで再現できる

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた（`sed` で 1 行だけ書き換え）。理由：単価が Lite の約 6 割の Micro に変えると、回答の中身・トークン数・費用・応答時間がどう変わるかを確かめるため
- plan の差分（最後の行と、変わるリソース）：`aws_lambda_function.chat` の環境変数 `MODEL_ID` だけが更新（update in-place）。適用は 7 秒で終わった（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）：「クラウドとは何ですか？一文で」を、会話の履歴なし（入力 11 トークン）で送った

| | Nova Lite（変更前、21:47） | Nova Micro 1 回目（22:16:29） | Nova Micro 2 回目（22:16:58） |
|---|---|---|---|
| 出力トークン | 27 | 48 | 39 |
| 実行時間（Duration） | 5,396.87 ms | 4,461.41 ms | 580.10 ms |
| 起動（Init Duration） | 337.10 ms | 355.10 ms | なし |
| 共有の Bedrock への切り替え | あり（約 2.3 秒後） | あり（約 1.4 秒後） | なし |
| 1 回あたりの推論の費用 | 約 0.0000071 ドル | 約 0.0000071 ドル | 約 0.0000058 ドル |

  - ログの `Using model:` が `us.amazon.nova-micro-v1:0` になり、モデルが変わったことを確かめた
  - Micro の回答も一文だったが、語句を並べた長い文になり、出力トークンが Lite の 1.4〜1.8 倍になった（各 1〜2 回の観測）
  - Micro の単価は Lite の約 6 割だが、出力が増えたぶん、1 回あたりの費用はほぼ同じだった。単価の安いモデルに変えても、安くなるとは限らない
  - 応答時間は公平に比べられなかった。設定を変えると Lambda は新しい実行環境で起動し直し、1 回目には起動（Init）と共有の Bedrock への切り替えの待ちが加わる。2 回目の 580 ms はそれらがない状態の値で、変更前の Lite ではこの状態を測っていない
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`git restore` では戻らない。`sed` で `model_id` を `us.amazon.nova-lite-v1:0` に書き直し、plan で `MODEL_ID` が `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` に戻るだけであることを確かめてから適用した。同じ質問を送り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確かめた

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

- 片付けの状況：済（2026-12-06 22:47。CLI で Lambda・API Gateway・Cognito・CloudFront・S3・CloudWatch Logs に simplechat のリソースが残っていないことを確認）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`（事前に `terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確認）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 16 件、DeleteMarkers 9 件を削除）
