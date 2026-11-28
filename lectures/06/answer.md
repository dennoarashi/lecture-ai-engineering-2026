# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 S3 バージョニングとは'})
- 気づき・疑問：
  自作のMCPサーバー、公開されているMCPサーバー、外部で稼働しているMCPサーバーの3種類の接続方法を確認した。設定ファイルに接続先を追加するだけで、利用可能なツールが1個から2個、さらに7個へと増えることが確認できた。また、AWSの検索ではモデルが自ら検索語を変更して再検索する点が興味深かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.pyに server.tool()(tools.get_lecture_summary) の1行を追加し、講義概要を取得するツールを公開した。エージェント本体と演習終了時の接続設定は変更せず、ツール一覧と実際の呼び出しを確認した。
- 結果：
  - 利用可能なツール数が7個から8個に増えた。
  - glossary_get_lecture_summary が一覧に表示された。
  - 「第2回では何を学びますか？」という質問に対し、以下のツールが呼び出された。
  - [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - 第2回のファインチューニングとLoRAに関する講義概要を取得できた。
  - pytestの結果：21 passed in 4.63s（全21件成功）
- 気づき・疑問：
  MCPを利用することで、エージェント本体を変更せず、サーバー側のコードを1行追加するだけで新しい機能を利用できることが確認できた。業務で使用しているECサイトや受注管理システムとの連携にも応用できる可能性を感じた。実際の業務に導入する際には、アクセス権限の管理や個人情報の取り扱いについても検討したい。