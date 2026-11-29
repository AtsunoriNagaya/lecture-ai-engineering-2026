# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
  `--mcp` なしでは関数を直接登録した `search_materials` の1個（第5回の状態）。`--mcp` ありでは `glossary_search_glossary` のように「サーバー名_」付きの名前で見える。説明文は `app/tools.py` の docstring がそのまま使われ、引数のスキーマに `title` が付く程度の違いしかなかった。
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
  「AIE2026の講座の宿題にある「3レベル」とは何ですか？」に対して `glossary_search_glossary({'query': '3レベル'})` が1回呼ばれ、モデル応答は2回、入力は 1,817 tokens、所要時間は 8.1 秒。「宿題の3レベル（基礎・実装・発展）」を正しく答えた。
  `--mcp` なし（第5回の資料検索）では `search_materials` を3回呼び、モデル応答は4回、入力は 11,665 tokens、所要時間は 24.6 秒。それでも「AIエンジニアリングの3層」と取り違えて答えた。用語集に載っている講座固有の言葉は、用語集ツールのほうが速く正確だった。
- MCP サーバーに公開したツールと、その説明文：
  `server.tool()(tools.get_lecture_summary)` を追加し、`glossary_get_lecture_summary`（「指定した回（1始まりの整数）の講義の要点を返す。…」）が見えるようになった。「第2回では何を学びますか？」では `glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。宿題で `glossary_make_quiz` も公開している（下記）。
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：
  `app/mcp_servers.json` に `uvx mcp-server-fetch` を足すと、ツールが4個になり `fetch_fetch`（引数 `url`, `max_length`, `start_index`, `raw`, `timeout_ms`）が増えた。「https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して」では `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})` が呼ばれ、INSTRUCTIONS を変えなくても要約できた。fetch の説明文には「このツールでインターネットにアクセスできるようになった」とモデルに言い聞かせる文が入っていて、外部サーバーの説明文がモデルの振る舞いを変えることを実感した。

## 宿題

- 取り組んだレベル：実装
- やったこと：
  - 第3回の `make_quiz(lecture)` を `app/tools.py` に移し、`app/mcp_server.py` で MCP ツールとして公開した
  - 範囲チェックを入れた。回が0以下なら「回の番号は1以上の整数で指定してください（指定値: N）」、用語がない回なら「第N回の用語は用語集にありません。用語がある回: 1, 2, 3, 4, 6」を返す。例外は投げず、モデルが言い直せる文で返すようにした
  - `tests/test_mcp_server.py` に TestModel のテストを2つ追加した。1つは `glossary_make_quiz` が `lecture` 引数付きで公開されていることを確かめる。もう1つは、TestModel が int 引数に 0 を入れることを利用して、範囲外メッセージが MCP 越しにツールの戻り値として返ることを確かめる。`tests/test_tools.py` にも関数単体のテストを足した（`uv run pytest -q` で 21 件すべて成功）
- 結果：
  - 正常系：「第2回の確認問題を1問出して」で `glossary_make_quiz({'lecture': 2})` が呼ばれ、docstring の指示どおり答えを伏せて問題だけを出した
  - 範囲外（`--trace`）：「第0回」「第9回」や「make_quiz ツールを使って第9回の…」と頼んでも、ツールは呼ばれなかった。INSTRUCTIONS の「対象は第1〜3回の本講義資料」を根拠に、モデルが先に断ったため
  - そこで FunctionModel で引数を固定して MCP 越しに呼び、モデルに戻る内容を確かめた
    - `{'lecture': 9}` と `{'lecture': 0}` は通常の ToolReturnPart として、上の案内文がそのまま戻る
    - `{'lecture': 'abc'}` は MCP サーバー側の引数検証で弾かれ、RetryPromptPart として「Error executing tool make_quiz: 1 validation error … Input should be a valid integer …」が戻る。モデルには「直して再試行せよ」という形で見える
- 気づき・疑問：
  - 範囲チェックを MCP サーバー側に入れても、エージェントの INSTRUCTIONS（第1〜3回）と用語集の範囲（1, 2, 3, 4, 6回）が食い違っていると、モデルはツールを呼ばずに INSTRUCTIONS を優先して断る。サーバーはクライアントを選ばずに使えるが、どの回が有効かはサーバー側を正とし、クライアント側の指示にはその範囲を書かないほうが一貫すると感じた
  - 型の誤りは SDK が自動で検証してリトライを促し、値の範囲は自分で書いたメッセージで返る。この2段構えになるので、範囲外のメッセージには「用意されている回」のように次に取れる行動を入れるのが有効だと考えた
