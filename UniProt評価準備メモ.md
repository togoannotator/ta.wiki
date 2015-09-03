## 評価データの分類 ##

|件数   |分類      |分類説明                                                  |
|-------|---------|----------------------------------------------------------|
|199935 |@@@      |利用                                                      |
|54030  |exact    |EMBL-CDSとUniProtが一致                                    |
|21122  |invalid  |UniProtアノテーション方針がNITE辞書と異なる                  |
|71141  |multiple |EMBL-CDS 1アノテーションに対してUniProtアノテーションが複数ある|
|17428  |unusable |EMBL-CDSのアノテーションが入力がIDのみなどで利用しない        |

## 分類例 ##
```
unusable:
        "AAA17222.1"    unusable                "Cyclopropane mycolic acid synthase 2"  "B2168_F3_130"  
        "AAA22219.1"    unusable                "Energy-coupling factor transporter ATP-binding protein EcfA1"  "unknown"
invalid:
        "AAA17058.1"    invalid         "Uncharacterized protein ML1221"        "Lepb1170_C1_162"       
        "AAA17073.1"    invalid         "Uncharacterized protein ML1222"        "Lepb1170_C3_229"

multiple:
        "AAA22995.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA22997.1"    multiple                "60 kDa chaperonin"     "GroEL" 
        "AAA21334.1"    multiple                "60 kDa chaperonin"     "heat shock protein 60" 
        "AAA22998.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA22503.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA22531.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA23319.1"    multiple                "60 kDa chaperonin"     "GroEL" 
        "AAA24961.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA23126.1"    multiple                "60 kDa chaperonin"     "putative GroEL protein"        
        "AAA22898.1"    multiple                "60 kDa chaperonin"     "immunoreactive protein"        
        "AAA25299.1"    multiple                "60 kDa chaperonin"     "HtpB"  
        "AAA22752.1"    multiple                "60 kDa chaperonin"     "GroEL" 
        "AAA19871.1"    multiple                "60 kDa chaperonin"     "heat shock protein"    
        "AAA25298.1"    multiple                "60 kDa chaperonin"     "58-kDa common antigen"

```


## TogoAnnotatorの結果、NITE辞書および評価データの関係 ##

| TogoAnnotator結果              	| クエリEMBL-CDSと辞書との関係             	| TogoAnnotator結果とUniProtとの比較                                                                                                                        	|
|--------------------------------	|------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------	|
| TogoAnnotator/ex#in_dictionary 	| EMBL-CDSがNITE/dictに一致                	| EMBL-CDSがUniProtでも利用されている or Uniprotデータが更新 or アノテーション方針の違い                                                                    	|
| TogoAnnotator/ex#convert       	| EMBL-CDSがNITE/dict_beforeに一致         	| UniProt一致の場合:  EMBL-CDS→UniProtの関係とNITE/dict_before→NITE/dictの関係が一致 UniProtと不一致の場合: Uniprotデータが更新 or アノテーション方針の違い 	|
| TogoAnnotator/cs               	| EMBL-CDSがNITE/dictに類似                	| 完全一致 or 類似の違いを除き、TogoAnnotator/ex#in_dictionaryと同等                                                                                        	|
| TogoAnnotator/bcs              	| EMBL-CDSがNITE/dict_beforeに類似         	| 完全一致 or 類似の違いを除き、TogoAnnotator/ex#convertと同等                                                                                              	|
| TogoAnnotator/no_hit           	| EMBL-CDSがNITE/dict_before、dictに不一致 	| NITE辞書がEMBL-CDS未対応                                                                                                                                  	|
| TogoAnnotator/del              	| EMBL-CDSがマニュアルキュレーションを必要 	| UniProtで複数候補がある場合もしくはアノテーション方針の違い                                                                                               	|

## 今後の作業方針 ##
* TogoAnnotator/ex,cs,bcsについて
* * NITE辞書before, NITE辞書after, 評価データbefore, 評価データafter でベン図を作成し、包含関係を確認
* * ベン図の各パートについて質的な確認する
* * * NITE辞書がEMBL-CDS/UniProtのキュレーションと一致具合を確認する
* * * TogoAnnotator/cs,bcsの結果とUniProtを比較することでTogoAnnotatorの評価する
* * * 辞書および評価データにおけるネスト構造を確認する 例）before:A protein → after:B protein、before:B protein → after:C protein
* * * NITE辞書がカバーしていない範囲をUniProt/Keywordで確認できそう
* TogoAnnotator/no_hit について
* * NITE辞書の未対応なアノテーションについて質的な確認する
* TogoAnnotator/del について
* * 要マニュアルチェックなアノテーションについて質的な確認する 

## 辞書のカバー率について ##
* NITE辞書before + NITE辞書before / NCBI nr で辞書のカバー率の算出が可能
* UniProt辞書の利用やTogoAnnotator/cs,bcsは辞書内のデータを返しているが、編集することでカバー率を上げる方向もありうる