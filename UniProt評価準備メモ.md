\begin{table}[]
\centering
\caption{My caption}
\label{my-label}
\begin{tabular}{lll}
TogoAnnotator結果                  & クエリEMBL-CDSと辞書との関係                  & TogoAnnotator結果とUniProtとの比較                                                                                                                                        \\
TogoAnnotator/ex\#in\_dictionary & EMBL-CDSがNITE/dictに一致               & \begin{tabular}[c]{@{}l@{}}・EMBL-CDSがUniProtでも利用されている\\ ・Uniprotデータが更新\\ ・アノテーション方針の違い\end{tabular}                                                                \\
TogoAnnotator/ex\#convert        & EMBL-CDSがNITE/dict\_beforeに一致       & \begin{tabular}[c]{@{}l@{}}UniProt一致の場合: \\ ・EMBL-CDS→UniProtの関係とNITE/dict\_before→NITE/dictの関係が一致\\ UniProtと不一致の場合:\\ ・Uniprotデータが更新\\ ・アノテーション方針の違い\end{tabular} \\
TogoAnnotator/cs                 & EMBL-CDSがNITE/dictに類似               & 完全一致 or 類似の違いを除き、TogoAnnotator/ex\#in\_dictionaryと同等                                                                                                               \\
TogoAnnotator/bcs                & EMBL-CDSがNITE/dict\_beforeに類似       & 完全一致 or 類似の違いを除き、TogoAnnotator/ex\#convertと同等                                                                                                                      \\
TogoAnnotator/no\_hit            & EMBL-CDSがNITE/dict\_before、dictに不一致 & NITE辞書がEMBL-CDS未対応                                                                                                                                                 \\
TogoAnnotator/del                & EMBL-CDSがマニュアルキュレーションを必要            &                                                                                                                                                                   
\end{tabular}
\end{table}