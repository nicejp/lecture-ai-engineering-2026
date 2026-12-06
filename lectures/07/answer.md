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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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
- STEP 4 の `cloudfront_distribution_id`：`E2A2DWZG7BW23X`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は`{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T03:38:22.592000+00:00 2026/12/06/[$LATEST]2e94ebaa08564bd49fdc9ea6bed5ce20 Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:38:26.056000+00:00 2026/12/06/[$LATEST]2e94ebaa08564bd49fdc9ea6bed5ce20 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、主にインターネットを通じて、リモートサーバー上でデータやアプリケーション、サービスを管理・提供する技術やサービスの総称です。（中略）代表的なクラウドサービスプロバイダーには、Amazon Web Services (AWS)、Microsoft Azure、Google Cloud Platformなどがあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 404, "totalTokens": 412, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:38:26.073000+00:00 2026/12/06/[$LATEST]2e94ebaa08564bd49fdc9ea6bed5ce20 REPORT RequestId: 9974fcbc-0a6b-4313-b5db-b5aa018ea8a6	Duration: 5257.92 ms	Billed Duration: 5597 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 338.34 ms
```

回答の本文は長いので途中を「（中略）」にした。ほかは表示のまま。

- 気づき・疑問：
  - CodespacesではなくローカルのUbuntu機で行った。Terraformは1.17.2でdevcontainerと同じ版にした。
  - STEP 1の`converse`で回答が返ったので、自分のアカウントのBedrockが使えている。ログに`Switching to the shared Bedrock role`は出ていない。
  - 401はAPI Gatewayが返していて、Lambdaのログには何も出なかった。Lambdaまで届かないので、ログインしていない人の呼び出しでは推論の料金がかからないのだと思う。
  - planのIAMポリシーで`bedrock:InvokeModel`の`Resource`が`"*"`になっていた。操作は2つに絞られているが、モデルは絞られていない。演習の指定モデル以外も呼べてしまうので、本番ならモデルのARNまで絞るほうがよさそう。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習のSTEP 1〜5を通した。planを読んでからapplyし、画面からログインして質問を1回送り、ログで確かめた。そのトークン数で月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-06 12:38（JST。ログはUTCで03:38）に「クラウドとは何ですか」という質問を送った。モデルは`us.amazon.nova-lite-v1:0`。入力8トークン、出力404トークン、`stopReason`は`end_turn`で、`maxTokens`の512には届いていない。Lambdaの実行時間は5257.92ms（課金は5597ms）、メモリは128MB中90MB。`Init Duration: 338.34 ms`が付いているので初回の起動（コールドスタート）を含む。`Using model`から`Bedrock response`まで約3.5秒で、時間のほとんどはBedrockの待ち。
  - 公開範囲：
    - 画面のURL（CloudFront）は誰でも開ける。ログインせずに`curl`で200が返った。ただしログイン画面までしか進めない。
    - APIはログインした人だけ。トークンなしで`POST /chat`を呼ぶと401になった。
    - サインアップはできない。画面にCreate Accountのタブがなく、planでも`allow_admin_create_user_only = true`だった。ログインできるのは`allowed_emails`に書いた自分のアドレス1件だけ。
    - 画面ファイルを置いたS3は一般公開を禁止していて、CloudFront経由でしか読めない（`aws_s3_bucket_public_access_block`と、CloudFrontだけを許すバケットポリシー）。
    - ログインしないとできないのは質問の送信。画面のHTMLとJSは見えるので、そこに秘密を置いてはいけない構成だと理解した。
  - 構成（`terraform state list`で44行。dataを除くとリソースは36）：
    - 画面の配信：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`とその設定3つ（公開禁止・ポリシー・CORS）、`aws_s3_object`が4つ（`index_html`、`config_js`、JSとCSS）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - APIの入口：`aws_api_gateway_rest_api.chatbot`を含めて`aws_api_gateway_*`が計17個。トークンを確かめるのは`aws_api_gateway_authorizer.cognito`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`
    - 回答の生成：Bedrockはリソースを作らず、`aws_iam_role_policy.chat_lambda_bedrock`の権限とLambdaの環境変数`MODEL_ID`で決まる
    - ログ：`aws_cloudwatch_log_group.chat_lambda`、書き込みの権限は`aws_iam_role_policy_attachment.chat_lambda_basic`
    - このほかにstate用のS3バケットが1つ（Terraformの管理外、スクリプトで作成）
  - 月額試算（推論のみ、無料利用枠は引いていない）：
    - 前提：利用者100人×1日10回×20日=20,000回/月。1回あたり入力8トークン、出力404トークン（上のログの`usage`。会話を続けない1問1答）。
    - 単価：Nova Liteは100万トークンあたり入力$0.06、出力$0.24（講義スライドp.95の値。米国内・Standard従量料金）。
    - 計算：20,000×(8×0.06+404×0.24)÷1,000,000=20,000×97.44÷1,000,000=約$1.95/月。
    - ほとんどが出力の分（入力は月$0.01ほど）。ただし会話を続けると過去のやりとりが入力に足されるので、たとえば5往復目の入力は8×5+404×4=1,656トークンほどになり、入力側が効いてくる。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの分は計算していない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツール（Claude Code）を使った箇所：ツールの導入、`aws`と`terraform`のコマンドの実行、planの要点の抜き出し、ログの取得、月額の計算、このanswer.mdの下書き。
  - 自分で行ったこと：AWSへのログインの許可、applyの承認（planの件数・権限・削除がないことの報告を読んでから承認した）、画面でのログインとパスワードの設定、質問の送信。
  - 確かめきれていないこと：単価はスライドの値で、料金ページの最新の値とは突き合わせていない。
- 気づき・疑問：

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

- 片付けの状況：済（2026-12-06）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=...`で削除の計画を保存し、36件の削除だけであることを見てから、その計画を`terraform apply`に渡した。そのため最後の行は`Destroy complete!`ではなくこの表示になった。そのあと`terraform state list`は0行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 残っていないことの確認：コンソールではなくAWS CLIの一覧（S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logs、us-east-1）で見て、どれも空だった。
