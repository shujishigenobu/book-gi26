
# 1.2 初めてのゲノム解析〜麹菌のゲノムを例に

ここでは初めてのゲノム解析の簡単な例として、麹菌（_Aspergillus oryzae_）のゲノムを取り上げる。麹菌はコウジカビとも呼ばれ、糸状菌の一種で、日本酒、醬油、味噌などの日本を代表する発酵食品の製造に欠かせない微生物である。


## 1.2.1 コウジカビゲノムを覗いてみる

コウジカビの標準株RIB40のゲノム配列は、GCF_000184455.2というID（アクセション番号と呼ぶ）で公的データベースに登録・公開されている。このような配列データは、DDBJ/NCBI/EBIといった国際データベースからインターネットを介して取得することができ、一般的にはFASTA形式のテキストファイルとして配布される。コウジカビゲノムの配列データは、NCBIのGenomeデータベース（https://www.ncbi.nlm.nih.gov/genome/）から、GCF_000184455.2というアクセション番号で検索してダウンロードできる。具体的には、`curl -o data.zip https://api.ncbi.nlm.nih.gov/datasets/v2/genome/accession/GCF_000184455.2/download?include_annotation_type=GENOME_FASTA`のコマンドでダウンロードできる。この場合data.zipというファイル名で保存されるので、unzipコマンドで解凍する。このオンラインコンテンツのsandbox.bio環境では、この方法でダウンロードしたGCF_000184455.2_ASM18445v3_genomic.fnaというFASTA形式のゲノム配列ファイルを、`AO.genome.fasta`という名前で保存してある。

この`AO.genome.fasta`ファイルの中身を確認しよう。lessコマンドでファイルを開くと、ゲノム配列の一部を確認できる。FASTA形式では、配列の先頭に`>`で始まるヘッダ行があり、その後に配列が続く。ヘッダ行には、配列のIDや説明が記載されている。

```bash
less AO.genome.fasta
```

ここから、seqkitを使って、配列の操作を行う。

## 2. 逆相補配列を取得する

```bash
seqkit seq -r -p input.fa
```

## 3. 標準遺伝暗号で翻訳する

```bash
seqkit translate input.fa
```

