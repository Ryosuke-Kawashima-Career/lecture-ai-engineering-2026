# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials, glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3 levels'})
- STEP 3 の [tool call]：fetch_fetch
- STEP 4 の [tool call]：aws_aws___read_documentation, aws_aws___list_regions, aws_aws___get_regional_availability, aws_aws___retrieve_skill
- 気づき・疑問： The more I use MCP servers, the more I realize that from a user's perspective, they are not so different from ordinary tool use. This is because what we do as engineers is register the servers on the config file in the similar way we do for external APIs. I believe that this is more of a server's issue not client ones. Probably whether the MCP becomes obsolete depends on how much it reduces the cost of managing APIs for providers.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：published `make_quiz` function for the MCP server and asked an edge case which makes a query about non-existent course material (quiz for lecture 99th).
- 結果：
when we ran the command `uv run python -m app.mcp_agent --list-tools`, we got the following response:
```text
[glossary_make_quiz]
  指定した回の講義内容をもとに、理解度を確認するクイズを作る。
  
  lecture は1始まりの講義回。存在しない回が指定された場合は、利用可能な回を返す。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
```
This shows the tool has been correctly registered with its correct names and descriptions.
Next we ran, the commands of `uv run python -m app.mcp_agent --trace "Create a quiz for Lecture 3."
uv run python -m app.mcp_agent --trace "Create a quiz for Lecture 99."`
The results were as follows:
```text
第3回の内容をもとに、理解度を確認するためのクイズを作成しました。ぜひ挑戦してみてください！

---

### 第3回 確認クイズ

1. **AIエージェントの基本構造を構成する3つの要素は何ですか？**
2. **ツールの説明文や型ヒントは、モデルのツール利用にどのような影響を与えますか？**
3. **取り消しにくい操作に対するガードレールの具体例を2つ挙げてください。**

---

（関係する回：第3回）

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 3})
[tool return] glossary_make_quiz -> 第3回のクイズ
1. AIエージェントの基本構造を構成する3つの要素は何ですか？
2. ツールの説明文や型ヒントは、モデルのツール利用にどう影響しますか？
3. 取り消しにくい操作に対するガードレールを2つ挙げてください。…
[usage] 入力 5,645 tokens / 出力 128 tokens / モデル応答 2 回
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第99回の講義資料は用意されていません。

現在用意されている回は以下の通りです：
- 第1回
- 第2回
- 第3回
- 第4回
- 第6回

どの回のクイズを作成しますか？お気軽にお申し付けください！

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の資料はありません。用意されている回: 01, 02, 03, 04, 06…
[usage] 入力 5,614 tokens / 出力 81 tokens / モデル応答 2 回
```
It detected the fact that there is no 99th class.
- 気づき・疑問：we realized that the comprehensible descriptions can enhance the likelihood of correct tools being selected by the Agent. The first step up is to making it a rule to write docstrings in a designated manner such as the one recommended by Google (Google Docstring). 
