## URL ##
* https://togoannotator.dbcls.jp/v2/
* http://http://vs13:5100

## システム構成 ##

## 環境構築 ##
### 1. レポジトリをダウンロード ###

```
git clone git@github.com:togoannotator/ta.git
```

### 2. Elasitcsearchインストール ###
elasticsearch公式dockerコンテナをdocker-composeで起動する。

```
cd app

# 初回の環境構築時は、docker-compose.ymlでvolumeマウント指定されているesdataディレクトリのグループ権限をrootに変更する。
mkdir esdata
chmod g+rwx esdata
sudo chgrp 0 esdata

# コンテナ起動
docker-compose up -d
```

### 3. TogoAnnotator辞書のデータロード ###
python実装のデータロードスクリプトを実行する

```
TODO：動作確認後に記載する
```
### 4. アプリケーションサーバ起動＆停止 ###
#### サーバ起動 ####
```
TODO：動作確認後に記載する
[togoannot@vs13 togoannotator]$ hypnotoad WebService/annotation2.pl 
### Text::Annotation
dictdir: dictionary/Dummy
md5name: bcf036b6f33e182d4705f4f5b1af13ac
Unprepare: Dictionary is reused. [TODO: checking whether or not the dictionary is present.]
Prepare: Curated Dictionary.
Prepare: Enzyme Dictionary.
Prepare: Locus Prefix Dictionary.
Prepare: Locus Tag Dictionary.
Prepare: Gene Symbol Dictionary.
Prepare: Pfam Dictionary.
Prepare: White List.
Prepare: Black List.
Prepare: Done.
Reading histogram.
Done.
Server ready.
Server available at http://127.0.0.1:5100
[togoannot@vs13 togoannotator]$ 
```

#### サーバ停止 ####
```
[togoannot@vs13 togoannotator]$ hypnotoad -s WebService/annotation2.pl 
### Text::Annotation
dictdir: dictionary/Dummy
md5name: bcf036b6f33e182d4705f4f5b1af13ac
Unprepare: Dictionary is reused. [TODO: checking whether or not the dictionary is present.]
Prepare: Curated Dictionary.
Prepare: Enzyme Dictionary.
Prepare: Locus Prefix Dictionary.
Prepare: Locus Tag Dictionary.
Prepare: Gene Symbol Dictionary.
Prepare: Pfam Dictionary.
Prepare: White List.
Prepare: Black List.
Prepare: Done.
Reading histogram.
Done.
Server ready.
Stopping Hypnotoad server 22658 gracefully.
[togoannot@vs13 togoannotator]
```