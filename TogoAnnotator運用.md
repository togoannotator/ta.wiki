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
* 辞書ファイルパスを定義ファイル　https://github.com/togoannotator/ta/blob/master/conf/dictionary.json

アプリケーションからはシンボリックリンクされた以下のJSONファイルを参照

* WebService/annotation.pl → WebService/annotation.json
* WebService/annotation2.pl → WebService/annotation2.json


### インデックス名 ###
| name | indices | path (niteAll) |
|---------------|-------------------------------------|-------|
| bacteria | tm_68c008bfb37f663c81d581287b267a20 | data/UniProtLeeCurated.txt.gz |
| ecoli | tm_f0a37107d9735025c81673c0ad3f1109 | data/dict_dfast_eco.txt.gz |
| lab | tm_e854a94641613372a4170daba28407ae | data/dict_dfast_lab.txt.gz |
| cyanobacteria | tm_53a186f8c95c329d6bddd8bc3d3b4189 | data/dict_cyanobacteria_20151120_with_cyanobase.txt.gz |
| ddbj | tm_744d16bcaaa1e30e2a3985e10265eff5 | data/Dummy.txt.gz |

**TODO: vs40:/opt/services/ta/data/の実在ファイルを確認する**
```
[tf@vs40 app]$ ls -l /opt/services/ta/data/
合計 1948
lrwxrwxrwx 1 togoannotator togoannotator      28  7月 13  2018 DDBJCurated.txt -> UniProtLeeCurated_unique.txt
-rw-rw-r-- 1 togoannotator togoannotator      60  7月 13  2018 Dummy.txt.gz
-rw-rw-r-- 1 togoannotator togoannotator 1017739 10月 13  2017 UniProtLeeCurated.txt.gz
-rw-rw-r-- 1 togoannotator togoannotator  968962  7月 13  2018 UniProtLeeCurated_unique.txt
lrwxrwxrwx 1 togoannotator togoannotator      52  8月 17  2017 dict_cyanobacteria_20151120_with_cyanobase.txt.gz -> ../dict_cyanobacteria_20151120_with_cyanobase.txt.gz
lrwxrwxrwx 1 togoannotator togoannotator      33  8月 17  2017 dict_cyanobacteria_curated.txt -> ../dict_cyanobacteria_curated.txt
lrwxrwxrwx 1 togoannotator togoannotator      24  8月 17  2017 dict_dfast_eco.txt.gz -> ../dict_dfast_eco.txt.gz
lrwxrwxrwx 1 togoannotator togoannotator      24  8月 17  2017 dict_dfast_lab.txt.gz -> ../dict_dfast_lab.txt.gz
lrwxrwxrwx 1 togoannotator togoannotator      77  8月 17  2017 dict_uniprot_dictionary_20161215.txt.gz -> /opt/services2/togoannot/togoannotator/ena_uniprot_dictionary_20161215.txt.gz
```

#### インデックステンプレートのロード ####
vs40:19200から取得
```
indexテンプレートを全部だとkibanaなどのすべてのindexテンプレートが落ちてくる
curl -XGET localhost:19200/_template > template.json

tm_dictのテンプレートのみを取得しロードしてみると405エラー
curl -XGET localhost:19200/_template/tm_dict > es/share/template_tm_dict.json


[tf@vs40 app]$ curl -H "Content-Type: application/json" -XPOST http://localhost:9200/_template/ -d @es/share/template_tm_dict.json |jq
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2749  100   102  100  2647   6438   163k --:--:-- --:--:-- --:--:--  172k
{
  "error": "Incorrect HTTP method for uri [/_template/] and method [POST], allowed: [GET]",
  "status": 405
}
[tf@vs40 app]$ cp es/share/template_tm_dict.json es/share/template.json 

そこで、 {"tm_dict:" }をJSONで編集して、POST

[tf@vs40 app]$ vi es/share/template.json 
[tf@vs40 app]$ curl -H "Content-Type: application/json" -XPOST http://localhost:9200/_template/tm_dict -d @es/share/template.json |jq
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2656  100    21  100  2635     76   9597 --:--:-- --:--:-- --:--:--  9616
{
  "acknowledged": true
}
```
#### pipelineのロード ####
以下のpipeline定義をPUT Pipeline APIを利用してロードする
https://github.com/togoannotator/ta/tree/elasticsearch/app/es/share/pipeline
（参考）https://www.elastic.co/guide/en/elasticsearch/reference/current/put-pipeline-api.html#put-pipeline-api

**TODO：curlでロードする**

#### データロード #####
python実装のデータロードスクリプトを実行する

* ガイドライン未対応データロードスクリプト
```
python36 /opt/togo_index/load_dict4es.py --file /opt/services2/togoannot/togoannotator/data/ConvTable_20190821.txt --index tm_744d16bcaaa1e30e2a3985e10265eff5
```
* ガイドライン対応データロードスクリプト
```
python3.6 pipeline_available_load_dict4es.py --file <TSVファイル名> --index <登録インデックス名>

```

* 実行コマンド
```
# cyanobacteria
[tf@vs40 app]$ python3  bin/pipeline_available_load_dict4es.py --file ../opt/togo_index/dict_cyanobacteria_20151120_with_cyanobase.txt --index tm_53a186f8c95c329d6bddd8bc3d3b4189 
```
**TODO：ロードの失敗を解消する**
ELASTICSEARCHのログ
```
ta_elasticsearch | [2020-03-24T18:41:21,028][DEBUG][o.e.a.b.T.BulkRequestModifier] [8c02e1bbab89] failed to execute pipeline [_none] for document [tm_53a186f8c95c329d6bddd8bc3d3b4189/_doc/0414e909e418e19e683b511dc0d4f411term_after]
ta_elasticsearch | java.lang.IllegalArgumentException: pipeline with id [judge-guideline-compliance] does not exist
ta_elasticsearch | 	at org.elasticsearch.ingest.IngestService.executePipelines(IngestService.java:407) [elasticsearch-7.6.0.jar:7.6.0]
ta_elasticsearch | 	at org.elasticsearch.ingest.IngestService.access$000(IngestService.java:75) [elasticsearch-7.6.0.jar:7.6.0]
ta_elasticsearch | 	at org.elasticsearch.ingest.IngestService$3.doRun(IngestService.java:384) [elasticsearch-7.6.0.jar:7.6.0]
ta_elasticsearch | 	at org.elasticsearch.common.util.concurrent.ThreadContext$ContextPreservingAbstractRunnable.doRun(ThreadContext.java:692) [elasticsearch-7.6.0.jar:7.6.0]
ta_elasticsearch | 	at org.elasticsearch.common.util.concurrent.AbstractRunnable.run(AbstractRunnable.java:37) [elasticsearch-7.6.0.jar:7.6.0]
ta_elasticsearch | 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128) [?:?]
ta_elasticsearch | 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628) [?:?]
ta_elasticsearch | 	at java.lang.Thread.run(Thread.java:830) [?:?]
```

**TODO：全インデックスのロードを検証後に記載する**

### 4. アプリケーションサーバ起動＆停止 ###
#### サーバ起動 ####
```
**TODO：動作確認後に更新する**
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

#### systemdを利用したサーバの起動および停止 ####

`/etc/systemd/system/togoannotator.service` の設置。ファイル内容は以下の通り。
```
[Unit]
Description=togoannotator

[Service]
Type=forking

ExecStart=/opt/services/ta/togoannotator.sh start
ExecReload=/opt/services/ta/togoannotator.sh restart
ExecStop=/opt/services/ta/togoannotator.sh stop

User=togoannotator

[Install]
WantedBy=multi-user.target
```

systemdに認識させるなどの初期設定方法は[こちら](https://qiita.com/tkato/items/6a227e7c2c2bde19521c)を参照。

```
$ systemctl list-unit-files | grep togo
togoannotator.service                         enabled
```

```
$ systemctl status togoannotator.service
● togoannotator.service - togoannotator
   Loaded: loaded (/etc/systemd/system/togoannotator.service; enabled; vendor preset: disabled)
   Active: active (running) since 火 2020-03-17 13:16:56 JST; 1 weeks 0 days ago
  Process: 11906 ExecStart=/opt/services/ta/togoannotator.sh start (code=exited, status=0/SUCCESS)
 Main PID: 11930 (/opt/services/t)
    Tasks: 5
   Memory: 1.3G
   CGroup: /system.slice/togoannotator.service
           ├─11930 /opt/services/ta/WebService/annotation2.pl
           ├─11931 /opt/services/ta/WebService/annotation2.pl
           ├─11932 /opt/services/ta/WebService/annotation2.pl
           ├─11933 /opt/services/ta/WebService/annotation2.pl
           └─11934 /opt/services/ta/WebService/annotation2.pl
```