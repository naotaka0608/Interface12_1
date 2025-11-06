# 説明
Interface12月号のサンプルプログラム


## 開発環境

- python 3.10.9  
- pip 25.3  
- nnvc 13.0


## HuggingFace で APIキーを取得
HuggingFace で APIキーを取得するには  


## 下記pipコマンドでインストール

- 仮想環境作成
```bash
$ pip install pipenv
$ pipenv --python 3
$ pipenv install langchain==0.3.0 langchain-community langchain-chroma langchain-huggingface chromadb pymupdf pandas transformers["ja"]
```

- 仮想環境作成

・pipfileに下記追加  
```bash
[scripts]  
start1 = "python -m src.prepare_data"
start2 = "python -m src.run_query"
```

## .envファイル
.envファイルを作成して、GeminiのAPIキーを入力
```txt
HUGGINGFACE_API="ここに取得したAPIキーを貼り付け"
```

## 実行 
```bash
$ pipenv run start1
$ pipenv run start2 "ここに質問"
```


## その他
下記のような 「初期化ルーチンの実行に失敗しました。」「Error loading：c10.dll 」というメッセージが表示


```bash
OSError: [WinError 1114] ダイナミック リンク ライブラリ (DLL) 初期化ルーチンの実行に失敗しました。 Error loading "C:\Users\elast\.virtualenvs\HuggingFace_LangChain2-3-XTBx7G\Lib\site-packages\torch\lib\c10.dll" or one of its dependencies.
```

- 下記URLのVS2015から2022までのランタイムを入れると動作  

https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist?view=msvc-170


-- 参考HP  
https://hamamuratakuo.hatenablog.com/entry/Stable-Diffusion-install