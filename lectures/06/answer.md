# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
 [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
 [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：信頼できないMCPサーバーを接続すると、説明文を使ってモデルの行動を操作される危険があるのではないかと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：用語集の MCP サーバー（app/mcp_server.py）に `server.tool()(tools.get_lecture_summary)` の1行を追加し、get_lecture_summary をツールとして公開した。エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変更していない。
- 結果：
  - `--list-tools` で、モデルに見えるツールが7個から8個に増え、`glossary_get_lecture_summary` が追加された。
  - 「第2回では何を学びますか？」と質問すると、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点（ファインチューニングとLoRA）をもとに回答した。
  - `uv run pytest -q` は 21 passed で、すべてのテストが通った。
- 気づき・疑問：エージェント側を何も変えていないのに、新しいツールが使えるようになった。エージェントは起動するたびにサーバーへツールの一覧を問い合わせるため、サーバー側に追加するだけで済む。これがMCPの便利な点だと分かった。
