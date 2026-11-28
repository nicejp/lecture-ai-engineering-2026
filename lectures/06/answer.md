# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary（`app.agent`のほうはsearch_materialsとmake_quizの2個）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})、aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service'})
- 気づき・疑問：Codespacesではなく自分のLinux機で動かした。設定ファイルに数行足しただけでツールが1個から7個に増えた。そのぶん入力トークンも増えていて、STEP 2は715だったのに、STEP 4は11,355だった（検索結果が長いのもあると思う）。fetch_fetchの説明文には「このツールでインターネットに接続できるようになった」とモデルに言い聞かせる文が入っていて、他人が書いた説明文がそのままモデルに渡るというのはこういうことかと思った。STEP 4は検索を2回していて、1回目は日本語、2回目は英語で引き直していた。awsのツール名はアンダースコアが3つ続いていて、サーバー側の名前がaws___で始まっているらしい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`の`TODO`の下に`server.tool()(tools.get_lecture_summary)`を1行足した。演習のあとに変えたのはこの1行だけで、`app/mcp_servers.json`と`app/mcp_agent.py`には触っていない。
- 結果：`--list-tools`の表示が7個から8個になり、`glossary_get_lecture_summary`が増えた。説明文は`app/tools.py`のdocstringがそのまま出ていた。「第2回では何を学びますか？」と聞くと、`[tool call]`が`glossary_get_lecture_summary({'lecture': 2})`になり、`[tool return]`に第2回の要点（ファインチューニングとLoRA）が返ってきた。モデル応答は2回、入力5,942／出力278トークン。`uv run pytest -q`は21 passed。
- 気づき・疑問：エージェント側を何も変えていないのにツールが増えたので、起動のたびにサーバーへ一覧を聞いているというのが実感できた。質問は「第2回」と書いただけなのに、引数は整数の2になっていた。型ヒントのintが引数の定義として渡っているからだと思う。STEP 2と同じ質問をもう一度聞いたら、呼ばれたのは同じglossary_search_glossaryだけなのに、入力が715から5,547トークンになっていた。fetchとawsのツール定義が毎回入力に入るからだと思う。使わないサーバーは設定から外したほうがいいのか、気になった。存在しない回を聞いたときの動きは試していない。
