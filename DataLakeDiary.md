過去のmdataを読み込むときにめちゃくちゃハマったところを残す
①Glueのクローラで読み込んだときに、ArrayがStringになってしまい、構造を理解してくれない
　ここは、力技でテキストを読み込んでデータ構造自体をStringからArrayになるように変換する。
　コードは次のように
　`file = file.replace('[', '').replace(']', '')
    file = file.replace('\\', '').replace(
        '"data":"{', '"data":{').replace('}",', '},').replace('"{}', '""')`