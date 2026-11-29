# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
  - glossary_search_glossary({'query': 'Amazon S3'})
- 気づき・疑問：STEP 4のタスクではawsのみ使用されるのかと思ったが、実際はglossary_search_glossaryも呼び出されているのが意外でした。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：引数が範囲外の時に返すメッセージは統一してreturnとraiseとで挙動を比較しました。
- 結果：エラーメッセージの場合、エラーとして出力されますが、LLMの回答自体は概ね同じになりました。
- 気づき・疑問：最初は第99回という講義回が存在しないという事実についてLLMからの回答では言及されていませんでしたが、何回か試すと最初の回答以外では言及するようになりました。やはりLLMですので僅かに回答の揺らぎがあり、場合によっては微妙な回答になると思いました。
