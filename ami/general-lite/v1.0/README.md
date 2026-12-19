# 『ゲノムインフォマティクス入門』汎用解析環境 — General AMI Lite v1.0

ISBN：9784621313329

## 概要

このAMIは、書籍『ゲノムインフォマティクス入門』の読者がAmazon EC2上でゲノム解析を実践するために構築した汎用解析環境である。本書で紹介した主要なコマンドラインソフトウェア、Rパッケージ、データベースおよび演習データをあらかじめ収録している。

第3章「納豆菌ゲノム解析」および第7章「RNA-seqデータ解析」の演習専用AMIとは異なり、本書全体を通じて利用できる共通の解析環境である。個人での学習はもちろん、大学の授業やハンズオン講習会などでの教育利用も想定している。

Lite版は、初学者から中級者を対象とし、小規模なインスタンスで基本的な解析を体験できるように構成している。大規模な計算やデータベースを必要とする一部のソフトウェアは収録していない。

詳しい演習手順や環境構築法については、書籍およびオンラインサポートを参照されたい。

- [書籍オンラインサポート（GitHub Wiki）](https://github.com/shujishigenobu/book-gi26/wiki)

## システム環境

| 項目 | 内容 |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| CPUアーキテクチャ | x86-64 |
| パッケージ管理 | Miniforge / Conda 26.9.4 |
| 動作確認に使用したEC2インスタンス | `m7i-flex.large`（2 vCPU、8 GiB RAM） |
| EBS容量 | 30 GiB |

上記の構成で環境構築および主要ソフトウェアの基本動作を確認しており、`m7i-flex.large` を標準のインスタンスタイプとする。より大規模なデータを解析する場合は、vCPU数やメモリ容量の大きいインスタンスへの変更、EBS容量の拡張などを検討されたい。なお、異なるCPU世代での動作は未検証である。

本環境にはデスクトップGUIを用意していないため、ローカルPCからSSHで接続して操作する。SSH接続にはVisual Studio Code（VS Code）のRemote - SSH機能を推奨する。

## ディレクトリ構成

主なファイルとディレクトリを以下に示す。

```text
/home/ubuntu/
├── README.md
├── miniforge3/
│   └── envs/
│       ├── GI-general/
│       ├── GI-genomescope/
│       ├── GI-hic/
│       ├── GI-repeat/
│       ├── GI-eggnog2/
│       ├── GI-dgenies/
│       ├── GI-muscle5/
│       └── GI-R/
├── bakta-db/
│   └── db-light/
├── busco_downloads/
│   └── lineages/
│       ├── bacteria_odb12.2/
│       └── bacillus_odb12.2/
├── dfam-db/
│   └── Dfam_4.0/
└── book-gi26/
    ├── Ch01/
    │   └── data/
    ├── Ch03/
    │   ├── data/
    │   └── output/
    ├── Ch07/
    │   ├── data/
    │   └── scripts/
    └── environments/
```

演習データは `~/book-gi26/` 以下に章別に配置されている。収録データを直接変更せず、別途作業ディレクトリを作成して解析を進めることを推奨する。

## Conda環境の利用方法

ソフトウェアは、用途や依存関係に応じて8つのConda環境に分けてインストールしてある。通常のゲノム解析には `GI-general` を使用し、必要に応じてほかの環境に切り替える。

| Conda環境 | 主な用途 |
|---|---|
| `GI-general` | ゲノム解析全般（標準環境） |
| `GI-genomescope` | k-mer解析・ゲノム特性推定 |
| `GI-hic` | Hi-Cリードの処理・スキャフォルディング |
| `GI-repeat` | 反復配列解析 |
| `GI-eggnog2` | eggNOG-mapper v2による機能アノテーション |
| `GI-dgenies` | ゲノム比較・ドットプロット |
| `GI-muscle5` | MUSCLE v5による多重配列アラインメント |
| `GI-R` | 統計解析・トランスクリプトーム解析・可視化 |

インストール済みの環境を確認するには、次のコマンドを実行する。

```bash
conda env list
```

標準環境を有効化する。

```bash
conda activate GI-general
```

例えば、SeqKitの動作を次のように確認できる。

```bash
seqkit version
```

別の環境へ切り替える場合は、目的の環境名を指定する。例えば、Rを使用する場合は以下を実行する。

```bash
conda activate GI-R
R
```

Rを終了するには、Rコンソールで `q()` を実行する。Conda環境を終了するには、シェルで `conda deactivate` を実行する。

第3章・第7章の専用AMIとはConda環境名が異なるため、オンラインサポートに記載された環境名を本AMIに対応するものに読み替える必要がある。例えば、`Ch03-natto-genome` および `Ch07-ex` は `GI-general`、`Ch03-R` および `Ch07-R` は `GI-R`、`Ch03-dgenies` は `GI-dgenies` に対応する。

## 収録ソフトウェア

### `GI-general`

ゲノム解析全般に使用する標準環境である。

#### 配列・データファイルの操作

| ソフトウェア | バージョン |
|---|---|
| SRA Toolkit | 3.4.1 |
| SeqKit | 2.14.0 |
| SAMtools | 1.24 |
| HTSlib（bgzip、tabix） | 1.24 |
| BCFtools | 1.24 |
| BEDTools | 2.31.1 |
| GffRead | 0.12.9 |
| GffCompare | 0.12.10 |
| Gfatools | 0.5.5 |
| UCSC wigToBigWig | 2.9 |

#### ゲノムアセンブリ・評価・スキャフォルディング

| ソフトウェア | バージョン |
|---|---|
| Jellyfish | 2.3.1 |
| Velvet | 1.2.10 |
| Flye | 2.9.7 |
| hifiasm | 0.25.0 |
| YaHS | 1.2.2 |
| BUSCO | 6.1.0 |

#### マッピング・配列検索・アラインメント

| ソフトウェア | バージョン |
|---|---|
| BWA | 0.7.19 |
| Bowtie2 | 2.5.5 |
| Minimap2 | 2.31 |
| BLAST+ | 2.17.0+ |
| DIAMOND | 2.2.8 |
| MMseqs2 | 20.ae60e |
| HMMER | 3.4 |
| MAFFT | 7.526 |
| MUSCLE | 3.8.1551 |

#### ゲノムアノテーション

| ソフトウェア | バージョン |
|---|---|
| Bakta | 1.12.2 |
| Prodigal | 2.6.3 |
| Liftoff | 1.6.3 |
| KofamScan | 1.3.0 |

#### トランスクリプトーム解析

| ソフトウェア | バージョン |
|---|---|
| HISAT2 | 2.2.3 |
| StringTie | 3.0.3 |
| Salmon | 1.10.3 |

#### 比較ゲノム解析

| ソフトウェア | バージョン |
|---|---|
| OrthoFinder | 2.5.5 |
| MUMmer | 4.0.1 |
| MCScanX | 1.0.0 |

Python 3.12系、Perl 5.32系、Ruby 3.4.13も利用できる。

このほか、AUGUSTUS、Infernal、tRNAscan-SE、Miniprot、FAMSA、ClustalW、PRANK、FastTree、IQ-TREE、RAxML、RAxML-NG、BBMap、MCL、AMRFinderPlus、Entrez Directなどが依存パッケージとしてインストールされている。これらの個別の動作や利用に必要な追加データ・設定については未検証である。

### `GI-genomescope`

```bash
conda activate GI-genomescope
```

| ソフトウェア | バージョン |
|---|---|
| GenomeScope 2 | 2.1.0 |
| Jellyfish | 2.3.1 |
| R | 4.4.3 |

### `GI-hic`

```bash
conda activate GI-hic
```

| ソフトウェア | バージョン |
|---|---|
| pairtools | 1.1.3 |
| BWA | 0.7.19 |
| SAMtools / HTSlib | 1.24 |
| YaHS | 1.2.2 |
| Python | 3.12.16 |
| NumPy | 1.26.4 |

pairtoolsのNumPy依存関係を考慮し、Hi-C関連ツールを独立した環境に収録している。

### `GI-repeat`

```bash
conda activate GI-repeat
```

| ソフトウェア | バージョン |
|---|---|
| RepeatMasker | 4.2.6 |
| RepeatModeler | 2.0.9 |
| RMBlast | 2.17.1+（実行コマンドの表示値） |
| FamDB | 3.0.0 |
| RECON | 1.10 |
| RepeatScout | 1.0.7 |
| TRF | 4.10.0rc2 |
| LTR_retriever | 3.0.8 |
| MAFFT | 7.526 |
| HMMER | 3.4 |

### `GI-eggnog2`

```bash
conda activate GI-eggnog2
```

| ソフトウェア | バージョン |
|---|---|
| eggNOG-mapper | 2.1.15 |
| DIAMOND | 2.0.15 |
| MMseqs2 | 16.747c6 |
| Python | 3.11.9 |

書籍との整合性を考慮し、eggNOG-mapperはv2系を採用した。解析には別途データベース（対応バージョン5.0.2など）の取得・設定が必要である。

### `GI-dgenies`

```bash
conda activate GI-dgenies
```

D-GENIES 1.5.0を利用できる。AWS上で起動したD-GENIESは、VS Codeのポート転送機能またはSSHトンネルを介してローカルPCのブラウザから操作できる。詳しくは[第3章のオンラインサポート](https://github.com/shujishigenobu/book-gi26/wiki/Ch03)を参照されたい。

### `GI-muscle5`

```bash
conda activate GI-muscle5
muscle -version
```

MUSCLE 5.3を利用できる。本書第9章ではMUSCLE v5を使用する。v3とv5では解析アルゴリズムおよびコマンドラインオプションが異なるため、`GI-general` に収録したMUSCLE v3とは別の環境で提供している。

### `GI-R`

```bash
conda activate GI-R
R
```

| ソフトウェア・Rパッケージ | バージョン |
|---|---|
| R | 4.4.3 |
| VennDiagram | 1.8.2 |
| edgeR | 4.4.0 |
| clusterProfiler | 4.14.0 |
| GO.db | 3.20.0 |
| AnnotationDbi | 1.68.0 |
| enrichplot | 1.26.1 |
| tximport | 1.34.0 |
| ggplot2 | 4.0.5 |
| ggridges | 0.5.7 |
| Rtsne | 0.17 |
| uwot | 0.2.5 |
| qvalue | 2.38.0 |

### システムユーティリティ

Ubuntuのパッケージ管理システム（apt）で管理されるツールとして、gnuplot-nox（6.0.0）、tree（2.1.1）なども利用できる。

## データベース

### Bakta

Baktaデータベースv6.0（light）を以下に収録している。

`~/bakta-db/db-light/`

容量は約4 GiBである。Baktaを実行するときは、`--db ~/bakta-db/db-light/` を指定することで、データベースのダウンロードを省略できる。

### BUSCO

以下の系統別データセットを収録している。

- `bacteria_odb12.2`
- `bacillus_odb12.2`

保存先：`~/busco_downloads/lineages/`

容量は合計約200 MiBである。収録済みのデータセットを利用する場合は、`--download_path ~/busco_downloads --offline` を指定する。これら以外の系統のデータセットが必要な場合は別途取得する。

### Dfam

Dfam 4.0の以下のファイルを収録している（合計約576 MiB）。

- `dfam40.0.h5`（root partition）
- `dfam40.curated.consensus.0.h5`（curated consensus）

保存先：`~/dfam-db/Dfam_4.0/`

`GI-repeat` を有効化すると、環境変数 `FAMDB_DATA_DIR` に上記のパスが設定される。

```bash
conda activate GI-repeat
echo "$FAMDB_DATA_DIR"
famdb.py -i "$FAMDB_DATA_DIR" info
```

本AMIにはDfamの全パーティションを収録しているわけではない。対象生物や解析手法によっては、追加のデータベースが必要となる。

### その他のデータベース

eggNOG-mapperおよびKofamScanのソフトウェア本体は収録しているが、これらの解析用データベースは収録していない。利用する際は各ソフトウェアの公式ドキュメントに従い、必要なデータベースを取得・設定する。大容量のデータベースを取得する際には、事前にEBSの空き容量を確認すること。

BLAST+やDIAMONDなどの検索用データベースも、解析目的に応じて別途用意する。

## 教材データとスクリプト

演習データは `~/book-gi26/` 以下に配置している。

| ディレクトリ | 主な内容 |
|---|---|
| `Ch01/data/` | 配列操作・ゲノム解析入門用のFASTAファイル |
| `Ch03/data/` | 納豆菌ゲノム、枯草菌168株のゲノム、比較用プロテオームなど |
| `Ch03/output/` | アセンブリ、BUSCO、Bakta、BLAST、OrthoFinder、Minimap2の解析結果のアーカイブ |
| `Ch07/data/` | シロイヌナズナのRNA-seqリード・参照トランスクリプト配列・定量結果・GOアノテーション |
| `Ch07/scripts/` | GAFからGMTへの変換スクリプト（`gaf2gmt.rb`） |

第3章・第7章では、解析の途中から演習を開始できるように、中間解析結果も収録している。

第7章のデータディレクトリには、6サンプル分のFASTQファイル（暗条件D1〜D3、明条件L1〜L3）、参照トランスクリプト配列、Salmonの定量結果（`salmon_results/*/quant.sf`）、推定カウント行列（`salmon_quant.txt`）、GOアノテーション（`tair.gaf` および `tair.gaf.gmt`）を収録している。

### 教材データの取得元

- GitHubリポジトリ：<https://github.com/shujishigenobu/book-gi26>
- 収録範囲：`chapters/` 以下
- コミットID：`258c8cd3a133b23b812ec0525c14567b062a7964`（2026年12月13日）
- 第7章RNA-seq入力データ：[ch07-data-v1.0](https://github.com/shujishigenobu/book-gi26/releases/tag/ch07-data-v1.0) の `cch7_ex.tar.gz`
- 第7章の定量結果とGOアノテーション：第7章専用AMI v1.0から取得

練習問題の追加教材は、今後のオンラインサポートおよびAMIの更新に合わせて整備する予定である。

## 演習の開始方法

例えば、第3章の配列データを利用する場合は、以下のように作業ディレクトリを作成する。

```bash
conda activate GI-general
mkdir -p ~/handson-ch03
cd ~/handson-ch03

cp ~/book-gi26/Ch03/data/natto_genome.fasta .
seqkit stats natto_genome.fasta
```

以降は書籍およびオンラインサポートに従って解析を進める。必要な入力ファイルは配布ディレクトリからコピーするか、シンボリックリンクを作成して利用する。

RのグラフはPDFやPNGファイルとして保存し、VS Codeなどで閲覧・ダウンロードできる。例えば、Rコンソールで以下を実行すると、作業ディレクトリにPDFファイルが作成される。

```r
pdf("example.pdf")
plot(1:10)
dev.off()
```

## 環境定義ファイルと解析の再現性（参考）

Conda環境およびシステムパッケージの情報を、`~/book-gi26/environments/` に収録している。

| ファイル | 内容 |
|---|---|
| `GI-*.yml` | Conda環境の構築履歴（`conda env export --from-history`） |
| `GI-*-linux-64.txt` | Linux x86-64用の明示的なCondaパッケージ一覧（バージョン・ビルドを含む） |
| `GI-*-packages.txt` | インストール済みCondaパッケージの一覧 |
| `apt-manual.txt` | aptで手動インストール扱いとなっているパッケージの一覧 |
| `apt-packages.tsv` | システムにインストールされているパッケージとバージョンの一覧 |

これらは環境構築時の記録であり、読者がソフトウェア構成を確認したり、環境を再構築したりする際の参考資料である。外部データベース、環境変数などの設定や、CPUの命令セットに関する条件は別途考慮する必要がある。異なるOSやCPUでの完全な再構築を保証するものではない。

収録ソフトウェアは書籍執筆時と一部バージョンが異なる。そのため、解析結果の数値、出力ファイル名、グラフなどが書籍と完全には一致しない場合がある。

本書の演習環境を維持するため、ソフトウェアの追加や更新が必要な場合は、既存のConda環境を変更せず、新たに環境を作成することを推奨する。

## Lite版に収録していないソフトウェア

Trinity、BRAKER3、InterProScan、dbCANなど、大きなディスク容量や計算資源を必要とするソフトウェアはLite版に収録していない。これらの一部については、今後提供予定のFull版への収録を検討している。また、CAP3、SignalPについては配布条件などを考慮し、収録を見送った。

各ソフトウェアの利用方法については、本書およびオンラインサポートを参照されたい。

## AWS利用料金

EC2インスタンスの稼働時間、EBS容量、ネットワークなどに応じてAWS利用料金が発生する。演習を行わない期間はインスタンスを停止（Stop）することで、EC2の計算料金を抑えられる。ただし、停止中もEBSなどの料金は発生する。

演習を完全に終え、環境が不要になった場合は、必要な解析結果を保存したうえでインスタンスを削除（Terminate）する。ルートEBS上のデータが失われる場合があるため注意すること。削除後も不要なリソースが残っていないか確認されたい。

本環境は無料利用枠や無料クレジットでの利用も想定して比較的小規模に構成しているが、無料での利用を保証するものではない。利用者の契約条件、対象リソース、残クレジットなどをAWSコンソールで確認されたい。

- [AWS Free Tier（無料利用枠）](https://aws.amazon.com/jp/free/)
- [Amazon EC2インスタンスのライフサイクル](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

## 利用条件・ライセンス・引用情報

### 利用条件

本AMIは書籍のオンラインサポートとして、非商用目的での個人学習、教育および学術研究のために提供する。これらの目的で利用する場合、著者の事前の許可は不要である。利用に関するフィードバックや改善提案を歓迎する。

本AMIの商用利用は認めない。商用利用を希望する場合や、利用条件について不明な点がある場合は、事前に著者に問い合わせられたい。

ただし、本AMIに収録されている第三者のソフトウェア、データベースおよび教材データには、それぞれの権利者が定めたライセンスが適用される。本AMIの利用方針は、第三者のライセンスにより認められている権利を変更・制限するものではない。

### 免責事項

本AMIは現状有姿（as is）で提供されるものであり、いかなる保証も行わない。利用者は自己の責任において本AMIを利用するものとし、その利用に起因する損害やトラブルについて、提供者は法令で認められる範囲において一切の責任を負わない。

### Bakta

- ソフトウェア：[Bakta](https://github.com/oschwengers/bakta)（GPL-3.0）
- データベース：Oliver Schwengers, [Bakta database v6.0](https://zenodo.org/records/14916843)
- データベースのライセンス：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 収録内容：light版。AMRFinderPlus用データベースは導入時に取得されたものを収録。
- 引用：Schwengers et al. (2021), Microbial Genomics. <https://doi.org/10.1099/mgen.0.000685>

### BUSCO

- データセット：[BUSCO Datasets](https://registry.opendata.aws/busco-data/)
- データセットのライセンス：[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)
- 収録内容：bacteria_odb12.2、bacillus_odb12.2
- 引用：Manni et al. (2021), Molecular Biology and Evolution. <https://doi.org/10.1093/molbev/msab199>

### Dfam

- 提供元：Dfam Consortium（<https://dfam.org/>）
- 収録内容：Dfam 4.0（2026年5月22日版）、root partitionおよびcurated consensus partition 0
- 解析・成果発表に利用する場合は、[Dfam公式サイト](https://dfam.org/about)に記載された引用情報を参照されたい。

<!-- 公開前確認：Dfam 4.0の収録HDF5ファイルに適用される正確なライセンスと再配布時の表示事項をリリース文書から確認し、この節に追記する。APIやFamDBソフトウェアのライセンスだけを根拠にしない。 -->

### Gene Ontologyアノテーション

- 提供元：Gene Ontology Consortium（GOC）
- 収録ファイル：`tair.gaf`（GAF 2.2、2025年7月24日生成）
- 元データ：The Arabidopsis Information Resource（TAIR、2025年7月1日生成）およびPANTHER（元ファイルのヘッダー参照）
- GOCのデータ利用・引用方針：[GO citation policy and license](https://geneontology.org/page/use-and-license)（GOCデータはCC BY 4.0）
- `tair.gaf.gmt` は元のGAFファイルをGMT形式に変換した派生データである。
- 引用：Ashburner et al. (2000), Nature Genetics. <https://doi.org/10.1038/75556>。併せてGO Consortiumの指定する更新論文を参照されたい。

<!-- 公開前確認：保存済みtair.gafの当該リリース・TAIR/PANTHER由来部分に追加の帰属表示や条件がないか確認し、該当するアーカイブURLと引用を追記する。 -->

### その他のソフトウェアおよび教材データ

収録ソフトウェア、参照配列、シーケンスデータ等の利用に際しては、各配布元のライセンス、利用条件、引用情報に従うこと。ソフトウェアの詳細は公式サイトおよびCondaパッケージのメタデータを参照されたい。

---

『ゲノムインフォマティクス入門』General AMI Lite — Version 1.0
