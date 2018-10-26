## 現行環境のESインデックス要素の構造 (vs13、cyanobacteria辞書、Perl版） ## 

* GET /dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableD/1
```
{
  "_index": "dict_53a186f8c95c329d6bddd8bc3d3b4189",
  "_type": "correct_definitions",
  "_id": "1",
  "_version": 1,
  "found": true,
  "_source": {
    "name": "CHP02588-containing protein",
    "frequency": 0,
    "normalized_name": "chp02588 containing protein"
  }
}

```
* 全てのtypeで構造は共通
```
GET /dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableD/1
GET /dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableE/1
GET /dict_53a186f8c95c329d6bddd8bc3d3b4189/convtable/1
GET /dict_53a186f8c95c329d6bddd8bc3d3b4189/correct_definitions/1
```

## 2018年度前期開発版のESインデックス要素の構造 (vs40、cyanobacteria辞書） ## 

orgNameを追加

* GET /mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableD/_search?q=iscsprotein で検索
```
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "hits": {
    "total": 1,
    "max_score": 11.247726,
    "hits": [
      {
        "_index": "mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189",
        "_type": "wospconvtableD",
        "_id": "AWWkAxtbq-WfsKsGQeOF",
        "_score": 11.247726,
        "_source": {
          "path": "/etc/logstash/data/53a/53a_D_input.json",
          "@timestamp": "2018-09-04T09:56:31.627Z",
          "orgName": "IscS protein",
          "name": "iscs protein",
          "@version": "1",
          "host": "vs40",
          "normalized_name": "iscsprotein",
          "frequency": 1
        }
      }
    ]
  }
}
```

* GET /mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableD/AWWkAxtbq-WfsKsGQeOF
```
{
  "_index": "mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189",
  "_type": "wospconvtableD",
  "_id": "AWWkAxtbq-WfsKsGQeOF",
  "_version": 1,
  "found": true,
  "_source": {
    "path": "/etc/logstash/data/53a/53a_D_input.json",
    "@timestamp": "2018-09-04T09:56:31.627Z",
    "orgName": "IscS protein",
    "name": "iscs protein",
    "@version": "1",
    "host": "vs40",
    "normalized_name": "iscsprotein",
    "frequency": 1
  }
}
```

* GET /mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189/wospconvtableE/AWWkC5Nxq-WfsKsGQnRO

```
{
  "_index": "mlttest_dict_53a186f8c95c329d6bddd8bc3d3b4189",
  "_type": "wospconvtableE",
  "_id": "AWWkC5Nxq-WfsKsGQnRO",
  "_version": 1,
  "found": true,
  "_source": {
    "path": "/etc/logstash/data/53a/53a_E_input.json",
    "@timestamp": "2018-09-04T10:05:46.727Z",
    "orgName": "IscS protein",
    "name": "ct1995",
    "@version": "1",
    "host": "vs40",
    "normalized_name": "ct1995",
    "frequency": 1
  }
}
```