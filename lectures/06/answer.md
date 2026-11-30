# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCPサーバーを利用することでタスクに対してより適切なツールを用意でき、それらを共有することができることを知った。
複数の同じようなToolのうち、どれがTool callされやすいのか、その判断を基盤モデルがどう行っているのかが疑問。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：map_server.pyにserver.tool()(tools.get_lecture_summary)を書き加えた。
- 結果：書き足したツールは認識され、以下の答えを得た。
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**をテーマに、事前学習とファインチューニングの違いや、効率よくモデルを適応させるPEFT・LoRAの仕組みを学びます。

### 主な内容
- **事前学習とファインチューニング**：それぞれの違いや、ファインチューニングが向く場面・向かない場面の理解。
- **SFT（教師あり微調整）**：入力と望ましい出力のペアを使った学習と、データの質・形式の重要性。
- **PEFTとLoRA**：全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることでメモリやコストを抑える仕組み。
- **QLoRAとの関係**：重みを4bit量子化してLoRAを適用する方法との違い。
- **演習**：Google Colab上で小さなモデルを架空FAQデータでLoRA学習させ、学習前後での出力変化を比較する。
- 気づき・疑問：なぜかmake quiz関係でPytestに一度ひっかかった。本課題には関係なさそうなので無視した。既存のchat GPTやclaude,copilot,Geminiを使用する場合でもToolやハーネスを加え、より専門性を特化させた運用はできるのだろうか
