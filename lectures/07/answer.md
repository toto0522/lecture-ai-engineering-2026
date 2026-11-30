# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`："E1WD3Q5PR81K6G"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-11-30T13:59:46.852000+00:00 2026/11/30/[$LATEST]efd5f4175a814d649dbbe1310556fa8c Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:59:50.065000+00:00 2026/11/30/[$LATEST]efd5f4175a814d649dbbe1310556fa8c Bedrock response: {"output": {"message": {"content": [{"text": "承認欲求とは、人間が持つ基本的な心理的ニーズの一つで、他人からの認知、評価、承認を求める欲求のことです。この欲求は社会的存在として他者との関係性を築く上で重要な役割を果たします。承認欲求が満たされることで、個人は自信を持ち、自己肯定感を高めることができます。\n\n承認欲求は以下のような形で表れることが多いです：\n\n1. **他人からの評価を求める傾向**：他人からの称賛や認識を得たいという欲求。\n2. **所属感の追求**：グループやコミュニティに属したいという欲求。\n3. **パフォーマンスの向上**：他人から認められるために、より良い成績やパフォーマンスを求める傾向。\n\n承認欲求は個人の成長や心理的健康に影響を与えることがあります。適度な承認欲求は自己肯定感やモチベーションの向上につながりますが、過剰な承認欲求はストレスや不安につながる可能性があります。また、他人の評価に過度に依存することで、自己価値感が歪む恐れもあります。\n\n文化や育ってきた環境によっても、個人の承認欲求の強さや表れ方は異なります。理解とバランスを保つことが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 311, "totalTokens": 321, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T13:59:50.072000+00:00 2026/11/30/[$LATEST]efd5f4175a814d649dbbe1310556fa8c REPORT RequestId: 8d144caa-7e44-4fae-ad41-f277fa4e2e8f   Duration: 5174.11 ms    Billed Duration: 5627 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 452.05 ms

```

- 気づき・疑問：初回ログイン前（仮パスワード状態）に誤って「Reset Password」を試したところ、確認コードメールが届かずエラーも表示されなかった。存在しないユーザーや未完了ユーザーの有無を外部に推測させないためのセキュリティ仕様だと理解した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装（片付けまで完了）
- やったこと：
- - AWS SSO ログイン、`terraform plan / apply` による初回デプロイ、公開 URL での認証・チャット応答・401 エラー・CloudWatch Logs の確認、`terraform state list` による構成確認、月額費用の試算を実施した（基礎）。
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変更して再デプロイし、同じ質問での応答時間・トークン数・回答品質を比較したうえで、元の `us.amazon.nova-lite-v1:0` へ切り戻した（実装）。
  - 最後に `terraform destroy` および `delete-state-bucket.sh` で AWS リソースと state 用バケットを片付け、コンソール上で残存がないことを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作（ログで確認した内容）**
    - 確認時刻：2026-11-30T13:59:46Z〜13:59:50Z（UTC）
    - 使用モデル：`us.amazon.nova-lite-v1:0`（自アカウントの Bedrock で直接応答）
    - トークン数（`usage`）：入力 10 tokens / 出力 311 tokens（計 321 tokens）
    - 実行時間・メモリ（`REPORT`）：Duration 5174.11 ms / Init Duration 452.05 ms（コールドスタート） / Billed Duration 5627 ms / Max Memory Used 90 MB（割当 128 MB）
  - **公開範囲**
    - 画面 URL（CloudFront）：インターネットから誰でもログイン画面を開ける。ただし S3 バケット自体はパブリックアクセスブロックにより直接アクセス不可で、CloudFront（OAC）経由のみ配信される。
    - サインアップ（Cognito）：`allow_admin_create_user_only = true` により画面からの新規登録は不可。`allowed_emails` に登録したユーザーのみログイン可能。
    - API（API Gateway）：`POST /chat` に Cognito Authorizer を設定。未ログイン（トークンなし）で呼ぶと `401` で拒否され、後段の Lambda や Bedrock は実行されない。
  - **構成（役割と `terraform state list` で確認した主なリソースの対応）**
    - 画面の配信（CDN）：Amazon CloudFront（`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`）
    - 画面ファイルの保存：Amazon S3（`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`、`aws_s3_bucket_public_access_block.website`）
    - 利用者の認証：Amazon Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`）
    - API の入口：Amazon API Gateway（`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod`）
    - アプリの処理：AWS Lambda（`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_lambda_permission.api_gateway`）
    - 回答の生成：Amazon Bedrock / Nova Lite（`aws_iam_role_policy.chat_lambda_bedrock`、Lambda 環境変数 `MODEL_ID`）
    - ログ：Amazon CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
    - state 管理（Terraform 管理外）：専用 S3 バケット（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）
  - **月額試算（無料利用枠を引く前）**
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月
    - 単価（Amazon Nova Lite / 米国・Standard 従量料金）：入力 $0.06 / 1M tokens、出力 $0.24 / 1M tokens
    - 試算①（今回の 1 ターン目実測値：入力 10 / 出力 311 tokens で計算）
      - 入力：20,000 × 10 = 0.2M tokens → 0.2 × $0.06 = $0.012
      - 出力：20,000 × 311 = 6.22M tokens → 6.22 × $0.24 = $1.4928
      - 推論月額合計：約 $1.50 / 月（$1.5048）
    - 試算②（会話履歴を含め平均入力 1,000 / 出力 311 tokens を想定した場合）
      - 入力：20,000 × 1,000 = 20M tokens → 20 × $0.06 = $1.20
      - 出力：$1.4928
      - 推論月額合計：約 $2.69 / 月（$2.6928）
    - その他の課金対象：上記に加え、Lambda（実行回数・メモリ×時間）、API Gateway（リクエスト数）、CloudFront（転送量・リクエスト数）、S3（容量・リクエスト）、CloudWatch Logs（取り込み・保存量）にも利用量に応じた費用が発生する（無料利用枠の条件は別途確認が必要）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Gemini）を使った箇所：手順の整理、長い `terraform plan` 出力の読み解き支援、Cognito の初回ログイン時エラーの原因切り分け、月額試算の検算と記録フォーマットの作成。
  - 自分で確かめた範囲：全コマンドの実行、`terraform.tfvars` の設定、plan の件数・マスキング結果の目視確認、公開 URL でのログインとチャット応答、401 エラーの返却、CloudWatch Logs および `terraform state list` の実出力の確認。
- 気づき・疑問：
  - 推論コストを試算してみると、Nova Lite 自体は月 2 万回使っても数ドル程度と安価である一方、複数ターンの会話では過去の履歴も毎回入力トークンに加算されるため、長文のやり取りが増えると入力側コストと応答時間が膨らむ点に注意が必要だと感じた。
  - 今回はコールドスタート時の `Init Duration`（452 ms）が課金時間に含まれていた。利用頻度が高い本番環境と、今回のように散発的に使う環境で、Lambda の実行時間や体感がどう変わるかも意識したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `simplechat/terraform/terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` から `"us.amazon.nova-micro-v1:0"` に変更した。
  - 理由：より軽量なテキスト特化モデルへ切り替えたとき、同じ質問に対する応答速度・トークン数・回答品質がどう変化するかを確認するため。
- plan の差分（最後の行と、変わるリソース）：
  - 変わるリソース：`aws_lambda_function.chat`（環境変数 `MODEL_ID` のみ `update in-place` で更新。作成・削除・置き換えはなし）
  ```text
    # aws_lambda_function.chat will be updated in-place
    ~ resource "aws_lambda_function" "chat" {
          id = "simplechat-chat"

        ~ environment {
            ~ variables = {
                ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
              }
          }
      }

  Plan: 0 to add, 1 to change, 0 to destroy.
  ```
- 変更の前後の結果（同じ質問での違い）：
  - 質問：「承認欲求とは何だと思いますか？」（会話をクリアして 1 ターン目で比較）
  - 変更前（`us.amazon.nova-lite-v1:0`）：入力 10 / 出力 311 tokens、Duration 5174.11 ms（Init Duration 452.05 ms）
  - 変更後（`us.amazon.nova-micro-v1:0`）：入力 10 / 出力 457 tokens、Duration 4923.83 ms（Init Duration 362.87 ms）
  - 違いの観察：Nova Micro は出力トークン数が約 1.5 倍に増えたにもかかわらず、応答時間はわずかに短くなり生成速度の速さを確認できた。一方で、冒頭に「承認欲求（せいげんよくきゅう）」と読み仮名の誤りが発生しており、モデル軽量化による日本語精度の低下（速度と品質のトレードオフ）が見られた。また環境変数の更新により再度コールドスタート（`Init Duration`）が発生した。
- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` に書き直し、`terraform plan -out=day7.tfplan` で `MODEL_ID` が `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` に戻る `Plan: 0 to add, 1 to change, 0 to destroy.` を確認してから `terraform apply day7.tfplan` を実行した。
  - 戻した結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で 7 秒ほどで完了し、`terraform output` の `model_id` が `"us.amazon.nova-lite-v1:0"` に戻ったことを確認した。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
