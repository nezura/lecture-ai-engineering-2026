# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  + website_bucket_name        = (known after apply)
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_s3_object.index_html will be created
  + resource "aws_s3_object" "index_html" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = <<-EOT
            <!DOCTYPE html>
            <html lang="ja">
              <head>
                <meta charset="utf-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1" />
                <meta name="theme-color" content="#000000" />
                <meta
                  name="description"
                  content="Amazon Bedrock を使用したチャットボットアプリケーション"
                />
                <title>Bedrock チャットボット</title>
                <!-- デプロイ時に、Terraform がここに config.js（API の URL など）を読み込むタグを差し込む -->
                <script type="module" crossorigin src="/assets/index-Y9S7VBKr.js"></script>
                <link rel="stylesheet" crossorigin href="/assets/index-CcxwEGk7.css">
              <script src="/config.js"></script></head>
              <body>
                <noscript>このアプリを実行するには、JavaScriptを有効にする必要があります。</noscript>
                <div id="root"></div>
              </body>
            </html>
        EOT
      + content_type           = "text/html"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "index.html"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-eedd63d3ad9ba6a5d64d74bdec"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E1FYVSJILCJXZS"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-10T09:49:46.469000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a Using model: us.amazon.nova-lite-v1:0
2026-12-10T09:49:49.641000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、いつでも聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-10T09:49:49.649000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a REPORT RequestId: 08bff6e9-1aba-4e7e-8f17-2b68cdab9da5       Duration: 4849.71 ms    Billed Duration: 5189 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 339.03 ms
2026-12-10T09:50:08.992000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a Using model: us.amazon.nova-lite-v1:0
2026-12-10T09:50:12.085000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a Bedrock response: {"output": {"message": {"content": [{"text": "LLMとは「Large Language Model」の略称で、大規模な言語モデルのことを指します。これは、自然言語処理技術に基づいて、広範なテキストデータを使用して訓練された人工知能モデルの一種です。これらのモデルは、自然言語の理解や生成、翻訳、要約、テキストの完成など、様々なタスクに対応できます。\n\nLLMの主な特徴には以下が含まれます：\n\n1. **大規模なデータセット**：LLMは、膨大な量のテキストデータ（例えば、書籍、ウェブサイト、論文など）を使用して訓練されます。これにより、幅広い知識や文脈を理解し、生成することができます。\n\n2. **多様なタスクへの適用**：LLMは、会話、テキストの翻訳、要約、テキストの完成、質問応答システムなど、様々な自然言語処理タスクに応用できます。\n\n3. **転移学習**：LLMは、特定のタスクに特化して再訓練することで、異なるタスクにも適用できる汎用性を持っています。これにより、新しいデータやタスクに迅速に適応できます。\n\n4. **生成能力**：LLMは、与えられたプロンプトやコンテキストに基づいて、人間に似たような自然なテキストを生成することができます。これは、会話エージェントやコンテンツ生成ツールの開発に役立ちます。\n\n5. **継続的な学習**：最新のテキストデータを使用してモデルを継続的に訓練することで、LLMは新しい情報や言語の変化に適応し、その精度や能力を向上させることができます。\n\nLLMは、研究者や開発者によってさまざまなプラットフォームやフレームワークで開発されており、多くの場合オープンソースとして公開されています。これにより、研究やアプリケーション開発の機会が広がっています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 37, "outputTokens": 424, "totalTokens": 461, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-10T09:50:12.089000+00:00 2026/12/10/[$LATEST]cc36b5b9dd6d47ffb4950952134ce89a REPORT RequestId: 208f5af6-9db8-44da-a464-04cc73660853       Duration: 3097.03 ms    Billed Duration: 3098 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：手順に従って、アプリを公開しLLMの質問を試した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
URLによる認証を実施し、チャットボットとして機能することを確認
- AI ツールを使った箇所と、自分で確かめた範囲：特になし
- 気づき・疑問：AWSを利用したビルドからデプロイまで体感できた。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-NNNNNNNNNNNN-us-east-1 を削除しました。
