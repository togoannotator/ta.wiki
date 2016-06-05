### 2015/2/5 @ 定山渓 ###

TogoAnnotatorの評価を行うために、TremblとSwissProtを用いて、TremblをTogoAnnotatorの入力とし、その出力をSwissProtと突合する。

* データ取得用URL: [http://www.uniprot.org/uniprot/?query=taxonomy:%22Bacteria%20%5B2%5D%22&fil=reviewed%3Ayes](http://tinyurl.com/uniprotBacteriaReviewed)
* 取得したファイル: [uniprot-taxonomy-Bacteria_Reviewed_remote.nt.gz, Google Drive上](https://drive.google.com/open?id=0BzSRwHTQsTZ0b1V0djl1UzRKWFk)

```
#!sh
[yayamamo@ep1 uniprot]$ grep '<http://purl.uniprot.org/core/fullName> "' uniprot-taxonomy-Bacteria_Reviewed_remote.nt | sort | uniq | perl -ne 'm{/SHA-384/(\w+)};$x=$1;m{"([^"]+)"};$y=$1;print join("\t",($x,$y)),"\n"' > ../TogoAnnotator/sha2fullnames.txt

[yayamamo@ep1 uniprot]$ grep '<http://purl.uniprot.org/core/recommendedName>' uniprot-taxonomy-Bacteria_Reviewed_remote.nt | sort | uniq | perl -ne 'if(m{/uniprot/(\w+)>}){$x=$1}elsif(m{/SHA-384/(\w+)> <}){$x=$1};m{/SHA-384/(\w+)> \.};$y=$1;print join("\t",($x,$y)),"\n"' > ../TogoAnnotator/uniprot2recommended.txt

[yayamamo@ep1 TogoAnnotator]$ grep -v '^<http://purl.uniprot.org/embl-cds' ../uniprot/uniprot-taxonomy-Bacteria_Reviewed_remote.nt | grep 'embl-cds' | sort | uniq | perl -ne 'if(m{/uniprot/(\w+)>}){$x=$1}elsif(m{/SHA-384/(\w+)> <}){$x=$1};m{/embl-cds/([\w.]+)> \.};next unless $x;$y=$1;print join("\t",($x,$y)),"\n"' > ./uniprot2embl.txt

[yayamamo@ep1 vos71]$ /data/yayamamo/vos71/bin/isql 1212 dba dba
Connected to OpenLink Virtuoso
Driver: 07.10.3207 OpenLink Virtuoso ODBC Driver
OpenLink Interactive SQL (Virtuoso), version 0.9849b.
Type HELP; for help and EXIT; to exit.
SQL> log_enable(2);

Done. -- 13 msec.
SQL> DB.DBA.TTLP_MT(file_to_string_output('/home/yayamamo/src/uniprot-taxonomy-Bacteria_Reviewed_remote.nt'),'','http://togoannotator.jp/bacteria');

Done. -- 841588 msec.
SQL> DB.DBA.RDF_LOAD_RDFXML_MT (file_to_string ('/home/yayamamo/src/keywords.rdf'), '', 'http://togoannotator.jp/bacteria');

Done. -- 9775 msec.

SQL> checkpoint;

Done. -- 34058 msec.
SQL> exit
```

### 2015/5/15 ###
データ取得用SPARQLクエリ
```
#!sparql
{
?uniprotid a <http://purl.uniprot.org/core/Protein> ;
  rdfs:seeAlso ?embl ;
  <http://purl.uniprot.org/core/recommendedName> [
    a <http://purl.uniprot.org/core/Structured_Name> ;
    <http://purl.uniprot.org/core/fullName> ?full ] ;
  <http://purl.uniprot.org/core/annotation> [
    a <http://purl.uniprot.org/core/Annotation> ;
    <http://www.w3.org/2000/01/rdf-schema#comment> ?comment ] .
?embl a <http://purl.uniprot.org/core/Nucleotide_Resource> .
FILTER (!strstarts(str(?embl), "file:"))
}
```
-----


http://www.ebi.ac.uk/ena/data/view/ACO60008.1

http://www.ebi.ac.uk/about/news/service-news/ena-release-123


* uniprot2ena.txt取得用のクエリ

Default Data Set Name (Graph IRI): http://togoannotator.jp/bacteria
```
#!sparql

select distinct (substr(str(?embl),34) as ?emblid) ?full {
?uniprotid a <http://purl.uniprot.org/core/Protein> ;
  rdfs:seeAlso ?embl ;
#  <http://purl.uniprot.org/core/annotation> [
#    a <http://purl.uniprot.org/core/Annotation> ;
#    <http://www.w3.org/2000/01/rdf-schema#comment> ?comment ] ;
  <http://purl.uniprot.org/core/recommendedName> [
    a <http://purl.uniprot.org/core/Structured_Name> ;
    <http://purl.uniprot.org/core/fullName> ?full ]
  .
?embl a <http://purl.uniprot.org/core/Nucleotide_Resource> .
FILTER (!strstarts(str(?embl), "file:"))
}
```
↑は↓のcurl内に含まれている部分。
```
#!sh
[yayamamo@ep1 ena]$ curl 'http://localhost:18890/sparql?default-graph-uri=http%3A%2F%2Ftogoannotator.jp%2Fbacteria&query=select+distinct+%28substr%28str%28%3Fembl%29%2C34%29+as+%3Femblid%29+%3Ffull+%7B%0D%0A%3Funiprotid+a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FProtein%3E+%3B%0D%0A++rdfs%3AseeAlso+%3Fembl+%3B%0D%0A%23++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2Fannotation%3E+%5B%0D%0A%23++++a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FAnnotation%3E+%3B%0D%0A%23++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23comment%3E+%3Fcomment+%5D+%3B%0D%0A++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FrecommendedName%3E+%5B%0D%0A++++a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FStructured_Name%3E+%3B%0D%0A++++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FfullName%3E+%3Ffull+%5D%0D%0A++.%0D%0A%3Fembl+a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FNucleotide_Resource%3E+.%0D%0AFILTER+%28%21strstarts%28str%28%3Fembl%29%2C+%22file%3A%22%29%29%0D%0A%7D&should-sponge=&format=text%2Ftab-separated-values&timeout=0&debug=on' > uniprot2ena.txt


zcat /data/yayamamo/ena/rel_std_pro_03_r123.dat.gz | perl -ne '/^FT   (\w+)/ && print;m,^FT\s{19}/(?:product|protein_id)=, && print' | less

zcat /data/yayamamo/ena/rel_std_pro_03_r123.dat.gz | perl -ne 'if($cdsflg && /^XX/){if($cdsflg){print join("\t", values %pair),"\n" if scalar values %pair==2;%pair=()};$cdsflg = 0}elsif(/^FT\s{3}(\w+)/){if($cdsflg){print join("\t", values %pair),"\n" if scalar values %pair==2;%pair=()};$cdsflg = ($1 eq "CDS")}elsif($cdsflg && m,^FT\s{19}/(product|protein_id)=(.+)$,){$pair{$1}=$2;$cont = ($2 !~ m,"$,)}elsif($cdsflg && $cont && m,^FT\s{19}([^/].+)$,){$pair{"product"} .= " ".$1;$cont = ($1 !~ m,"$,)}' | less

[yayamamo@ep1 ena]$ zcat rel_std_pro_*_r123.dat.gz | ./get_pairs.pl | gzip -9c > pairs.txt.gz

[yayamamo@ep1 ena]$ ./match.pl | gzip -9c > matched.txt.gz 
```

* get_pairs.pl
```
#!perl
#!/usr/bin/perl

use warnings;
use strict;
use Fatal qw/open/;

my ($cdsflg, $cont);
my %pair;

while(<>){
    if($cdsflg && /^XX/){
        if($cdsflg){
            print join("\t", values %pair),"\n" if scalar values %pair==2;
            %pair=();
        }
        $cdsflg = 0;
    }elsif(/^FT\s{3}(\w+)/){
        if($cdsflg){
            print join("\t", values %pair),"\n" if scalar values %pair==2;
            %pair=();
        }
        $cdsflg = ($1 eq "CDS");
    }elsif($cdsflg && m,^FT\s{19}/(product|protein_id)=(.+)$,){
        $pair{$1}=$2;
        $cont = ($2 !~ m,"$,);
    }elsif($cdsflg && $cont && m,^FT\s{19}([^/].+)$,){
        $pair{"product"} .= " ".$1;
        $cont = ($1 !~ m,"$,);
    }
}

__END__
```

* match.pl
```
#!perl

#!/usr/bin/perl

use PerlIO::gzip;
use Fatal qw/open/;

my %pair;

open(my $fh, "<:gzip", "pairs.txt.gz");
while(<$fh>){
    chomp;
    my($id, $product) = split /\t/;
    $pair{$id} = $product;
#    print $id, "---", $product, "\n";
}
close($fh);

open($fh, "uniprot2ena.txt");
while(<$fh>){
    next if index($_, '"emblid"') == 0;
    chomp;
    my($id, $uniprot) = split /\t/;
    my $match = $pair{$id} // "---";
    if($match ne "---"){
        print join("\t", ($id, $uniprot, $match)), "\n";
    }
}
close($fh);

__END__
```

keyword情報との関係を取得する。

```
#!sparql

select distinct (str(substr(str(?embl),34)) as ?emblid) ?keyword_uri (str(?klabel) as ?keyword) {
?uniprotid a <http://purl.uniprot.org/core/Protein> ;
  <http://purl.uniprot.org/core/classifiedWith> ?keyword_uri ;
  rdfs:seeAlso ?embl ;
  <http://purl.uniprot.org/core/recommendedName> [
    a <http://purl.uniprot.org/core/Structured_Name> ;
    <http://purl.uniprot.org/core/fullName> ?full ]
  .
?embl a <http://purl.uniprot.org/core/Nucleotide_Resource> .
?keyword_uri <http://www.w3.org/2004/02/skos/core#prefLabel> ?klabel .
FILTER (!strstarts(str(?embl), "file:"))
}
```
下記の要領で実行してuniprot2enaWkeywords.txtを取得。

```
#!sh

[yayamamo@ep1 ena]$ curl -g 'http://localhost:18890/sparql?default-graph-uri=http%3A%2F%2Ftogoannotator.jp%2Fbacteria&query=select+distinct+%28str%28substr%28str%28%3Fembl%29%2C34%29%29+as+%3Femblid%29+%3Fkeyword_uri+%28str%28%3Fklabel%29+as+%3Fkeyword%29+%7B%0D%0A%3Funiprotid+a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FProtein%3E+%3B%0D%0A++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FclassifiedWith%3E+%3Fkeyword_uri+%3B%0D%0A++rdfs%3AseeAlso+%3Fembl+%3B%0D%0A++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FrecommendedName%3E+%5B%0D%0A++++a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FStructured_Name%3E+%3B%0D%0A++++%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FfullName%3E+%3Ffull+%5D%0D%0A++.%0D%0A%3Fembl+a+%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2FNucleotide_Resource%3E+.%0D%0AOPTIONAL%7B%0D%0A%3Fkeyword_uri+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23prefLabel%3E+%3Fklabel+.%0D%0A%7D%0D%0AFILTER+%28%21strstarts%28str%28%3Fembl%29%2C+%22file%3A%22%29%29%0D%0A%7D&should-sponge=&format=text%2Ftab-separated-values&timeout=0&debug=on' > uniprot2enaWkeywordsOptional.txt
```
* TogoAnnotatorによる出力とUniProtとの比較を含めたファイルの取得。
```
#!sh
[togoannot@sv01 togoannotator]$ ./count4venn.pl | grep ^TogoAnnot | gzip -9c > uniprot_evaluation/eval_result_w_UniProtKeywords_20151015.txt.gz 
```

```
#!text
FT   source          1..1374
FT   rRNA            1..1374
FT                   /product="16S ribosomal RNA"
FT   source          1..4388
FT   CDS             complement(<1..315)
FT                   /product="DNA-polymeraseIII"
FT                   /protein_id="CAA04471.1"
FT   CDS             512..1900
FT                   /product="xanthine dehydrogenase"
FT                   /protein_id="CAA04469.1"
FT   CDS             1897..4230
FT                   /product="xanthine dehydrogenase"
FT                   /protein_id="CAA04470.2"
FT   source          1..1446
FT   rRNA            1..1446
FT                   /product="16S ribosomal RNA"
FT   source          1..1440
FT   rRNA            <1..>1440
FT                   /product="16S ribosomal RNA"
...
```
CDSから、productとprotein_idのペアを抽出する。

```
#!text
    http://purl.uniprot.org/uniprot/Q2YKY9 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#type ( describe )
            http://purl.uniprot.org/core/Protein
        http://www.w3.org/2000/01/rdf-schema#seeAlso ( describe )
            http://purl.uniprot.org/ensemblbacteria/CAJ12671
            http://purl.uniprot.org/interpro/IPR012413
            http://purl.uniprot.org/string/359391.BAB2_0505
            http://purl.uniprot.org/oma/HVAWCAN
            http://purl.uniprot.org/geneid/3827602
            http://purl.uniprot.org/biocyc/BMEL359391:GJOQ-2751-MONOMER
            http://purl.uniprot.org/pride/Q2YKY9
            http://purl.uniprot.org/embl-cds/CAJ12671.1
            http://purl.uniprot.org/embl-cds/AAC31618.1
            http://purl.uniprot.org/hogenom/HOG000274446
            http://purl.uniprot.org/eggnog/NOG08130
            http://purl.uniprot.org/kegg/bmf:BAB2_0505
            http://purl.uniprot.org/biocyc/BABO359391:GKDV-2751-MONOMER
            http://purl.uniprot.org/patric/17848550
            http://purl.uniprot.org/refseq/YP_418695.1
            http://purl.uniprot.org/orthodb/EOG6358FW
            http://purl.uniprot.org/pfam/PF07886
        http://purl.uniprot.org/core/attribution ( describe )
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B593900C
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390010
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001D
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390021
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390023
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001F
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390017
        http://purl.uniprot.org/core/mnemonic ( describe )
            14KL_BRUA2
        http://purl.uniprot.org/core/citation ( describe )
            http://purl.uniprot.org/citations/9673296
            http://purl.uniprot.org/citations/16368972
            http://purl.uniprot.org/citations/16299333
        http://purl.uniprot.org/core/sequence ( describe )
            http://purl.uniprot.org/isoforms/Q2YKY9-1
        http://purl.uniprot.org/core/classifiedWith ( describe )
            http://purl.uniprot.org/keywords/732
            http://purl.uniprot.org/go/0009405
            http://purl.uniprot.org/go/0016021
            http://purl.uniprot.org/go/0005886
            http://purl.uniprot.org/keywords/843
            http://purl.uniprot.org/go/0030246
            http://purl.uniprot.org/keywords/1003
            http://purl.uniprot.org/keywords/1133
            http://purl.uniprot.org/keywords/430
            http://purl.uniprot.org/keywords/1185
        http://purl.uniprot.org/core/proteome ( describe )
            http://purl.uniprot.org/proteomes/UP000002719#Chromosome%20II
        http://purl.uniprot.org/core/version ( describe )
            46
        http://purl.uniprot.org/core/encodedBy ( describe )
            file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939007
        http://purl.uniprot.org/core/annotation ( describe )
            http://purl.uniprot.org/SHA-384/E9C13708216F9C729E6203EC9920A0010FD33B598B1B5A51288419E03A7C896E1EB938959B9B04CFDF705BF3B4164D31
            http://purl.uniprot.org/SHA-384/BCA573991555A9991F234B6309BB9DA95A3345FD3BAB26EFFA06094BDD1399F3848E7D431E00E7EA37F7B31711D8C203
            http://purl.uniprot.org/annotation/PRO_0000361296
            http://purl.uniprot.org/SHA-384/24AFFE6CE3319910DEB0C4605B1B8610293AF247EAD8554F28C40EEAFCF49B8EAC25BA048F0575EF8D76B651204B5697
            http://purl.uniprot.org/SHA-384/401587A718D795DF5DF21CA26D3E340FC6FB51A42ADCE2123B750A8E686779DCCCEE70BC5357696272B307AB90C42E97
            http://purl.uniprot.org/SHA-384/413623D0B05E6EBDA8B9405EB88AD20EEC7FAADF778CCC3367844F66E297363F7D02C0FB465FDCE4892EF78094FB3EDA
            http://purl.uniprot.org/SHA-384/A90E3CC831A4E1ABB079241B1EAE726A9E312F1B924394B41F0181566A52FDD128284B7D26EA1D6DA4C3970C5F63F86C
            http://purl.uniprot.org/SHA-384/E17F867A0A3C69B7AE9CFCB81AE7A21DCB02F7B5B9DC4C4F06F66AAFB1A1792B924FCDB805AB5A831907A931885C72C4
        http://purl.uniprot.org/core/existence ( describe )
            http://purl.uniprot.org/core/Evidence_at_Protein_Level_Existence
        http://purl.uniprot.org/core/recommendedName ( describe )
            http://purl.uniprot.org/SHA-384/9D617DE9305E5D1EB036322D16CCAE7B19A7B156EFF785974125C971FE95A2B371006E3416A8A30625609934963F19A5
        http://purl.uniprot.org/core/replaces ( describe )
            http://purl.uniprot.org/uniprot/Q44701
            http://purl.uniprot.org/uniprot/Q578L8
        http://purl.uniprot.org/core/reviewed ( describe )
            1
        http://purl.uniprot.org/core/organism ( describe )
            http://purl.uniprot.org/taxonomy/359391
        http://purl.uniprot.org/core/created ( describe )
            2009-01-20+09:00
        http://purl.uniprot.org/core/modified ( describe )
            2015-01-07+09:00
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390015 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001A ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001C ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939001E ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939002 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390020 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B59390022 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939004 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
    file:///home/yayamamo/src/uniprot-taxonomy_Bacteria_reviewed.rdf#_5132594B5939005 ( describe )
        http://www.w3.org/1999/02/22-rdf-syntax-ns#subject ( describe )
            http://purl.uniprot.org/uniprot/Q2YKY9
```