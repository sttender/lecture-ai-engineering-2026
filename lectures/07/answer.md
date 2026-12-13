# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.で間違いありませんでした
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：ターミナルのログが多すぎて遡れません

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed
- STEP 4 の `cloudfront_distribution_id`：E6YA0CX3KTWTC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-13T16:45:47.850000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:45:48.830000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！おつかれさまです。いかがお過ごしですか？今日は何か特別なことがありましたか？お話ししたり、質問があればどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 41, "totalTokens": 49, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:45:48.833000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a REPORT RequestId: f7bb6e9a-54e5-4722-bdf6-944af86c5923    Duration: 2776.96 ms    Billed Duration: 3126 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 348.91 ms
2026-12-13T16:46:02.128000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:46:03.098000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Bedrock response: {"output": {"message": {"content": [{"text": "すごいですね！チャットボットの作成はとても興味深いプロジェクトです。どんな機能を組み込んだり、どのような目的で作られたのか、ぜひ教えてください！また、チャットボットの開発にはどんな挑戦がありましたか？何かアドバイスやサポートが必要なことがあれば、喜んでお手伝いしますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 62, "outputTokens": 76, "totalTokens": 138, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:46:03.100000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a REPORT RequestId: a53a5fec-4142-48de-b913-0fb8e2f6ccf9    Duration: 971.99 ms     Billed Duration: 972 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-13T16:46:21.351000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:46:22.783000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a Bedrock response: {"output": {"message": {"content": [{"text": "私の言語モデルは、最新の自然言語処理技術に基づいて構築されています。具体的な名前を言うのは難しいですが、広く知られているモデルの系譜に属しています。オープンソースの言語モデルや、特定の企業や研究機関が開発したモデルを基にしている可能性があります。\n\nこれらのモデルは、大量のテキストデータから学習され、自然言語を理解し、生成する能力を備えています。言語モデルの構築には、多くのデータと計算資源が必要で、最新の技術と研究が反映されています。\n\nもし具体的な技術的な詳細やモデルの背景について知りたいことがあれば、喜んでお答えします！また、チャットボットの開発や自然言語処理に関する質問があれば、どんどん聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 150, "outputTokens": 178, "totalTokens": 328, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:46:22.791000+00:00 2026/12/13/[$LATEST]ce7d994c4c6c4136b177bb7821f3ca9a REPORT RequestId: 5246a258-d6c7-44be-9137-7aee8b29ffa4    Duration: 1439.92 ms    Billed Duration: 1440 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：演習の STEP 5 までを終え、ログ（aws logs tail）、ログイン前の API の結果（curl）、cognito.tf の設定（grep）、terraform state list を確かめた。そのうえで、動作・公開範囲・構成・月額試算をまとめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - STEP 5 のログで、2026-12-13 16:45〜16:46（UTC）に3回のチャットが処理されたことを確かめた
    - 使ったモデルは us.amazon.nova-lite-v1:0（ログの「Using model」）
    - トークン数（入力／出力）：1回目 8／41、2回目 62／76、3回目 150／178
    - 実行時間（Lambda の Duration）：1回目 2,776.96 ms（Init Duration 348.91 ms の起動を含む）、2回目 971.99 ms、3回目 1,439.92 ms
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開ける。ただし、ログインしないとチャットはできない
    - API：ログインしていない状態で呼ぶと HTTP/2 401（UnauthorizedException）で拒否された。API Gateway の Cognito オーソライザー（aws_api_gateway_authorizer.cognito）が、ログインで得たトークンを確認している
    - サインアップ：cognito.tf で allow_admin_create_user_only = true になっているため、利用者が自分でアカウントを作ることはできない。使えるのは Terraform で登録したユーザー（aws_cognito_user.allowed[0]）だけ
    - S3：aws_s3_bucket_public_access_block.website で直接の公開を止めていて、aws_s3_bucket_policy.website と aws_cloudfront_origin_access_control.website によって、CloudFront 経由でしか画面のファイルを読めない
  - 構成（terraform state list で確認。リソースは36個）：
    - 画面の配信：aws_cloudfront_distribution.website（配信）、aws_s3_bucket.website（保存先）、aws_s3_object.index_html・aws_s3_object.frontend・aws_s3_object.config_js（画面のファイル）
    - ログイン（認証）：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
    - API の受付：aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_stage.prod（OPTIONS と gateway_response は、ブラウザからの呼び出しを許可する CORS の設定）
    - チャットの処理：aws_lambda_function.chat。aws_lambda_permission.api_gateway で API Gateway からの呼び出しを許可している
    - LLM の呼び出し：Amazon Bedrock（Nova Lite）。Bedrock 自体は Terraform のリソースではなく、aws_iam_role.chat_lambda と aws_iam_role_policy.chat_lambda_bedrock で Lambda に呼び出しを許可している
    - ログ：aws_cloudwatch_log_group.chat_lambda（aws_iam_role_policy_attachment.chat_lambda_basic でログの書き込みを許可）
  - 月額試算：
    - 前提：100人 × 1日10回 × 20日 = 20,000回／月。1回あたり入力 約73トークン・出力 約98トークン（STEP 5 の3回の平均）。単価は Nova Lite（US East）の入力 $0.06・出力 $0.24（100万トークンあたり）
    - 推論の月額：20,000 × (73 × 0.06 + 98 × 0.24) / 1,000,000 ≈ 約 $0.56
    - 会話が長く続き、毎回3回目と同じ量（入力150・出力178）になった場合は約 $1.03
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、利用量に応じて別にかかる。無料利用枠を引く前の金額で計算した
- AI ツールを使った箇所と、自分で確かめた範囲：ログの読み取り方、terraform state list のリソースを役割ごとに分ける作業、月額試算の計算。
- ログの読み取り方、terraform state list のリソースを役割ごとに分ける作業、月額試算の計算
- 気づき・疑問：会話を続けると、入力トークンが 8 → 62 → 150 と増えた。チャットは会話の履歴を毎回まとめて送るので、長い会話ほど1回あたりの費用が上がる。月額試算でも、会話の長さの仮定で金額が約2倍変わった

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
- `terraform destroy` の最後の行：Releasing state lock. This may take a few moments...
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-**********us-east-1 を削除しました。
