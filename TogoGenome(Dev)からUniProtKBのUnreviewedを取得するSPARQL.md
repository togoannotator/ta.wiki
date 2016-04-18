http://dev.togogenome.org/sparql-test にて以下のクエリを実行する
```
#!SPARQL
DEFINE sql:select-option "order"

PREFIX : <http://purl.uniprot.org/core/>

SELECT ?refseq ?uniprot ?l
FROM <http://togogenome.org/graph/uniprot>
WHERE {
    ?refseq :database <http://purl.uniprot.org/database/RefSeq> .
    ?uniprot rdfs:seeAlso ?refseq ;
      :reviewed false ;
      :attribution ?attr .
  [] :attribution ?attr ;
      rdf:predicate :fullName ;
      rdf:object ?l .
}
OFFSET 0 LIMIT 100
```
これの総件数は13,163,274。100万件制限があるため、下記の要領で結果を取得する。
```
#!sh
[yayamamo@ep1 refseq]$ for s in `seq 14` ; do f=`expr $s - 1`; f=`expr $f \* 1000000`; echo $f ; url='http://dev.togogenome.org/sparql-test?default-graph-uri=&query=DEFINE+sql%3Aselect-option+%22order%22%0D%0A%0D%0APREFIX+%3A+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2F%3E%0D%0A%0D%0ASELECT+%3Frefseq+%3Funiprot+%3Fl+%7B%0D%0A++GRAPH+%3Chttp%3A%2F%2Ftogogenome.org%2Fgraph%2Funiprot%3E+%7B%0D%0A++++%3Frefseq+%3Adatabase+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fdatabase%2FRefSeq%3E+.%0D%0A++++%3Funiprot+rdfs%3AseeAlso+%3Frefseq+%3B%0D%0A++++++%3Areviewed+false+%3B%0D%0A++++++%3Aattribution+%3Fattr+.%0D%0A++%5B%5D+%3Aattribution+%3Fattr+%3B%0D%0A++++++rdf%3Apredicate+%3AfullName+%3B%0D%0A++++++rdf%3Aobject+%3Fl+.%0D%0A++%7D%0D%0A%7D%0D%0Aoffset+'${f}'%0D%0Alimit+1000000&format=text%2Ftab-separated-values&timeout=0&debug=on'; (curl $url | gzip -9c > UniProtKB_unreviewed2RefSeq_${s}.txt.gz ) 2> /dev/null ;  done
```

