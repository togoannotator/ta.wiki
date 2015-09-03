* TogoAnnotatorの結果、NITE辞書および評価データとの関係性を整理した

| TogoAnnotator結果              	| クエリEMBL-CDSと辞書との関係             	| TogoAnnotator結果とUniProtとの比較                                                                                                                        	|
|--------------------------------	|------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------	|
| TogoAnnotator/ex#in_dictionary 	| EMBL-CDSがNITE/dictに一致                	| EMBL-CDSがUniProtでも利用されている or Uniprotデータが更新 or アノテーション方針の違い                                                                    	|
| TogoAnnotator/ex#convert       	| EMBL-CDSがNITE/dict_beforeに一致         	| UniProt一致の場合:  EMBL-CDS→UniProtの関係とNITE/dict_before→NITE/dictの関係が一致 UniProtと不一致の場合: Uniprotデータが更新 or アノテーション方針の違い 	|
| TogoAnnotator/cs               	| EMBL-CDSがNITE/dictに類似                	| 完全一致 or 類似の違いを除き、TogoAnnotator/ex#in_dictionaryと同等                                                                                        	|
| TogoAnnotator/bcs              	| EMBL-CDSがNITE/dict_beforeに類似         	| 完全一致 or 類似の違いを除き、TogoAnnotator/ex#convertと同等                                                                                              	|
| TogoAnnotator/no_hit           	| EMBL-CDSがNITE/dict_before、dictに不一致 	| NITE辞書がEMBL-CDS未対応                                                                                                                                  	|
| TogoAnnotator/del              	| EMBL-CDSがマニュアルキュレーションを必要 	| UniProtで複数候補がある場合もしくはアノテーション方針の違い                                                                                               	|
