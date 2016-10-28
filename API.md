# 2016/10/28

## API案 ##
### メソッド1 ###
* 入力: String
* 出力: JSON

### メソッド2 ###
* 入力: Stringのリスト
* 出力: JSON

## ユーザ向けサービス ##
* DDBJ登録アノテーションファイルを入力したときの便利なもの

### DDBJ登録形式をパース ###
* DDBJ登録形式 http://www.ddbj.nig.ac.jp/sub/mss/annotation_file-j.html
* https://github.com/ddbj/ddbj_validator/blob/annotated_sequence_validator/misc/tf/submission_tsv2json でパースしたコードをperlに書き換えたが、実際に必要なのは、qualifier = 'product' の時に qualifier_valueをTogoAnnotatorの入力とする部分のみ

```
#!perl

#!/usr/bin/env perl

use strict;
use warnings;
use utf8;
use Data::Dumper;

my $hash = {};
my $cache = {};
my $line = 1;
while (<>){
    chomp;
    my ($entry, $feature, $location, $qualifier, $qualifier_value) = split /\t/, $_, -1;
    my $feature_id = '';
    if ($line == 1) {
        $cache = {'entry' => $entry, 'feature' => $feature, 'location' => $location };
        $feature_id = $entry."#feature:".$location.":".$feature;
        $hash->{$entry}->{$feature_id} = $cache;
    }else{
        my $idx = '';
        $cache->{'entry'} = $entry if $entry;
        $cache->{'feature'} = $feature if $feature;
        $cache->{'location'} = $location if $location;
        $feature_id = $cache->{'entry'}."#feature:".$cache->{'location'}.":".$cache->{'feature'}.".". $idx;
        $hash->{$cache->{'entry'}}->{$feature_id}->{'location'} = $cache->{'location'};
        $hash->{$cache->{'entry'}}->{$feature_id}->{'feature'} = $cache->{'feature'};
        $hash->{$cache->{'entry'}}->{$feature_id}->{'entry'} = $cache->{'entry'};
        #$hash->{$cache->{'entry'}}->{$feature_id} = $cache;

        if ($qualifier eq 'product'){
            print $qualifier_value."\n";
        }
    }
    #$hash->{$cache->{'entry'}}->{$feature_id} = $cache;
    push( @{$hash->{$cache->{'entry'}}->{$feature_id}->{'qualifiers'}}, {'key'=> $qualifier, 'value' => $qualifier_value}, 'line' => $line++);
    #$line +=1;

}
#print Dumper $hash;
```