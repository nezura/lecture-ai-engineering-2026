# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})  
                         aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3 developer guide'})
- 気づき・疑問：外部のMCPサーバの呼び出しも簡単な設定で行えることがわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：get_lecture_summaryツールを追加しツールの確認、追加したツールが呼び出せることの確認を実施
- 結果：  
--list-toolsで追加したツール名の取得：  
```
[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
```  

"第2回では何を学びますか？ "を質問  
```
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**について学びます。

### 主な内容
- **事前学習とファインチューニングの違い**: ファインチューニングが向く場面や向かない場面の理解。
- **SFT（教師ありファインチューニング）**: 入力と望ましい出力のペアで学習させる仕組み。
- **PEFTとLoRA**: 全パラメータを更新せず、小さな低ランク行列だけを学習させることで、必要なGPUメモリや保存容量を大きく削減する手法（LoRA）の考え方。
- **演習**: Google Colab上で小さなモデル（Qwen3.5-0.8Bなど）を使い、架空のFAQデータでLoRA学習を体験します。

関連する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,944 tokens / 出力 191 tokens / モデル応答 2 回
```

- 気づき・疑問： 質問文によって、ツールを呼び分け、適切な選択を行ってくれることがわかった。
