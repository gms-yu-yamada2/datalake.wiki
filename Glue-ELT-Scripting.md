作成中

# DynamicFlame

DynamicFrameはAWS Glueで独自に定義されたデータ構造のようです。

DataFrameのようなテーブル形式でデータ
DataFrameと異なり列ごとのデータ型が異なるものにも柔軟な対応が可能

という特徴があるそう

## Relationalize
ネスとかされたJSONをアンネスとしてフラットな形にする関数
次のようなスキーマが定義された場合にこのAPIがどのように動作するかを調べた
    列名      データ型
1 deviceid    int
2 mdataarray array

`dfc_root_table_name = "root" # default value is "roottable"`
`dfc_root_mdataArray_name = "root_mdataArray"`
`relationalize1 = Relationalize.apply(frame = datasource0, staging_path = glue_temp_storage, name = dfc_root_table_name, transformation_ctx = "relationalize1")`
`deviceid_data = relationalize1.select(dfc_root_table_name)`
`mdataArray_data = relationalize1.select(dfc_root_mdataArray_name)`

relationalize1 には deviceidのDynamicFrameとmdataArrayのDynamicFrameが存在している(らしい。この表現でいいのか？)
deviceid_dataとmdataArrayをそれぞれ取り出す場合、selectを使用しtable名を取り出せばOK
apply時に使用した名前を使用すれば、最初のテーブルが、
apply時に使用した名前+列名？を使用すれば、別のテーブルが取得できる

# 参考文献
[AWS GlueのDynamicFrameの動きを見てみる](https://dev.classmethod.jp/articles/aws-glue-dynamicframe/)