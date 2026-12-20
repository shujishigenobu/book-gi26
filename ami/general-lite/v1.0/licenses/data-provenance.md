# Data provenance / 演習データの出典と来歴

対象：book-gi26-general-lite-v1.0  
整理日：2026-12-19  
更新日：2026-12-20  
状態：TAIR10利用ポリシー・Salmon動作確認反映版（他の未確認事項は継続管理）

本ファイルは、書籍『ゲノムインフォマティクス入門』（ISBN 9784621313329）の演習用AMIに収録した入力データおよび中間解析結果について、元データの出典、本書の演習用に行った処理、利用条件を記録するものである。

Bakta、BUSCO、Dfam、GOアノテーションなどの参照データベースに関する詳細は、[database-licenses.md](database-licenses.md) を参照されたい。

## 1. 配布元と収録時点

- 書籍・教材：[book-gi26 GitHub repository](https://github.com/shujishigenobu/book-gi26)
- 著者・教材整備：重信秀治 (Shuji Shigenobu)
- AMI内の演習データ：`/home/ubuntu/book-gi26/`

GitHubの `chapters/` 以下から収録したファイルは、以下のコミットに基づく。

- Commit：[`258c8cd3a133b23b812ec0525c14567b062a7964`](https://github.com/shujishigenobu/book-gi26/tree/258c8cd3a133b23b812ec0525c14567b062a7964/chapters)
- Commit date：2026-12-13 (JST)

第7章の入力データの一部は、GitHub Releasesから別途取得している。

- Release：[ch07-data-v1.0](https://github.com/shujishigenobu/book-gi26/releases/tag/ch07-data-v1.0)
- Archive：[`cch7_ex.tar.gz`](https://github.com/shujishigenobu/book-gi26/releases/download/ch07-data-v1.0/cch7_ex.tar.gz)
- SHA-256（AMI作成時に取得した圧縮アーカイブ）：

```text
3cfe65dc73e7640837905db462fdf7693d68a61e1ae16cd72113ab3ddeb809bd  cch7_ex.tar.gz
```

このアーカイブを展開して `Ch07/data/` に配置し、macOS由来の補助ファイルを除去した。第7章の中間解析結果とGOアノテーションは、書籍第7章専用AMI（`ami-0d550c105bec28f24`）から追加した。

## 2. 第1章：ゲノム情報解析の導入

収録場所：`~/book-gi26/Ch01/data/`

| 収録ファイル | データの内容 | 元データ・識別子 |
|---|---|---|
| `input.fa` | FASTA操作演習用の20塩基の短い配列 | 本書の演習用配列（作成経緯は要確認） |
| `AMYA1_ASPRO.aa.fasta` | 麹菌 *Aspergillus oryzae* RIB40のα-アミラーゼ | UniProtKB/Swiss-Prot [P0C1B3](https://www.uniprot.org/uniprotkb/P0C1B3/entry)（AMYA1_ASPOR） |
| `AMYB1_HUMAN.aa.fasta` | ヒトのα-アミラーゼ1B | UniProtKB/Swiss-Prot [P0DTE7](https://www.uniprot.org/uniprotkb/P0DTE7/entry)（AMY1B_HUMAN） |
| `POC1B3.cds.fa` | 麹菌α-アミラーゼのCDS配列 | FASTAヘッダーにP0C1B3、BAE62808を記録。元の塩基配列アクセッションと抽出経緯は要確認 |
| `GCF_000184455.2_ASM18445v3_genomic.fna` | 麹菌RIB40の参照ゲノム | NCBI RefSeq [GCF_000184455.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000184455.2/) (ASM18445v3) |
| `AO.genome.fasta` | 上記の参照ゲノムを演習用のファイル名にしたもの | 同じNCBI RefSeqアセンブリ |

配列識別子は収録元コミットのFASTAヘッダーで確認した。ファイル名 `POC1B3.cds.fa` の「O」は、アクセッション P0C1B3 の数字の「0」と異なるが、既存の配布名を維持している。

麹菌の参照ゲノムのアセンブリ提供元は、独立行政法人製品評価技術基盤機構（NITE）である。

- NCBI RefSeq：GCF_000184455.2
- BioSample：SAMD00067075
- [アセンブリ情報（UCSC GenArk）](https://hgdownload.soe.ucsc.edu/hubs/GCF/000/184/455/GCF_000184455.2/html/GCF_000184455.2_ASM18445v3.description.html)

GitHubの収録元コミットにおいて、`AO.genome.fasta` と `GCF_000184455.2_ASM18445v3_genomic.fna` は同一のGit blob（`4a801360637aba49ba8d18a993f5ef1321592ae1`）であり、同一内容であることを確認した。第1章の検証で `AO.genome.fasta` は12配列、総長37,912,014 bpであった。

## 3. 第3章：納豆菌ゲノム解析

### 3.1 入力ファイル

収録場所：`~/book-gi26/Ch03/data/`

| 収録ファイル | 内容 | 出典 |
|---|---|---|
| `GCF_000009045.1_ASM904v1_genomic.fna` | 枯草菌 *Bacillus subtilis* subsp. *subtilis* strain 168の参照ゲノム | NCBI RefSeq [GCF_000009045.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000009045.1/) (ASM904v1) |
| `BS168_GCF_000009045.1/download.zip` | 同じ参照ゲノムのNCBI Datasets配布アーカイブ | NCBI Datasets（アーカイブの内部構成、収録アノテーション版は要確認） |
| `UP000000625_83333.fasta.gz` | 大腸菌 *Escherichia coli* K-12 MG1655のプロテオーム | UniProt [UP000000625](https://www.uniprot.org/proteomes/UP000000625), Tax ID 83333 |
| `UP000001570_224308.fasta.gz` | 枯草菌 strain 168のプロテオーム | UniProt [UP000001570](https://www.uniprot.org/proteomes/UP000001570), Tax ID 224308 |
| `natto_genome.fasta` | 本書の演習でアセンブルした納豆菌ゲノム | 第3章のPacBio HiFiリードを用いたFlyeによる解析結果 |

納豆菌の元リードのアクセッションは、本書関連演習の記録では `DRR463117` である。公開レコードの独立した再照合は未実施のため、元リードの正確な対応・提出者の情報を確定の際に確認する。

- [DDBJ DRA run DRR463117](https://ddbj.nig.ac.jp/resource/sra-run/DRR463117)
- [ENA DRR463117](https://www.ebi.ac.uk/ena/browser/view/DRR463117)

元のHiFiリード自体は本AMIに収録していない。納豆菌ゲノムの収録FASTAについては、2コンティグ、総長4,211,563 bpであることを動作検証時に確認している。

### 3.2 中間解析結果

収録場所：`~/book-gi26/Ch03/output/`

以下は第3章の演習を途中から開始できるように、GitHubの教材リポジトリで配布されている解析結果を収録したものである。

| 収録ファイル | 内容・生成ツール |
|---|---|
| `fly_output.tar.gz` | Flyeによるゲノムアセンブリ結果 |
| `busco_out.tar.gz` | BUSCOによるゲノム完全性評価 |
| `bakta-light_out.tar.gz` | Bakta（light DB）によるアノテーション |
| `blast_outputs.tar.gz` | BLASTによる配列検索結果 |
| `minimap2_output.tar.gz` | minimap2による配列比較結果 |
| `orthofinder_out.tar.gz` | OrthoFinderによるオルソログ解析結果 |

これらは元リード、参照ゲノム、プロテオームや解析用データベースを用いて生成された派生データである。元データに由来する情報の権利・出典表示は、解析結果を再利用する際にも考慮すること。参照データベース本体や第三者のソフトウェアをアーカイブ内に同梱していないかについては、必要に応じて内部ファイルを確認する。

AMIの作成後、6つのアーカイブすべてが `tar -tzf` で正常に読み取れることを確認した。これはアーカイブの整合性の確認であり、収録した結果の全ファイルが元解析と同一であることを保証するものではない。

## 4. 第7章：RNA-seqデータ解析

### 4.1 入力データ

収録場所：`~/book-gi26/Ch07/data/`

本書7.5節の演習用に、シロイヌナズナ（*Arabidopsis thaliana*）の明条件と暗条件を比較するRNA-seqデータを収録している。各条件3個体、計6サンプルの生物学的レプリケートである。前処理済みのシングルエンドリードを用いる。実験とデータの詳細については、本書7.5.1–7.5.2節を参照されたい。

| 収録ファイル | 内容 | 出典・来歴 |
|---|---|---|
| `Athaliana_transcript_ref.fasta` | 各遺伝子につき代表的な転写産物1本を選択した参照配列セット | JGI Phytozome、TAIR10（genome ID: 167）。元ファイルは `Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz` |
| `IlluminaReads/D1_R1.fastq` | 暗条件、レプリケート1 | 下記の演習用RNA-seqデータ |
| `IlluminaReads/D2_R1.fastq` | 暗条件、レプリケート2 | 同上 |
| `IlluminaReads/D3_R1.fastq` | 暗条件、レプリケート3 | 同上 |
| `IlluminaReads/L1_R1.fastq` | 明条件、レプリケート1 | 同上 |
| `IlluminaReads/L2_R1.fastq` | 明条件、レプリケート2 | 同上 |
| `IlluminaReads/L3_R1.fastq` | 明条件、レプリケート3 | 同上 |

#### 参照トランスクリプト配列

元の配布ファイルは、米国DOE Joint Genome Institute（JGI）のPhytozomeが提供する `Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz` である。TAIR10の遺伝子アノテーションに基づき、各遺伝子の代表転写産物（primary transcript）を選んだ配列セットである。著者が内容を照合し、演習用ファイルと元の配布データの内容が同一であることを確認した（ファイル名のみ変更）。具体的な代表転写産物の選定基準は、Phytozomeの資料を参照する。

- [JGI Phytozome](https://phytozome-next.jgi.doe.gov/)
- [PhytozomeのArabidopsis配布ファイル一覧（NERSC）](https://portal.nersc.gov/cfs/plant/phytozome_bundle/Athaliana/)
- [元の配布ファイル](https://portal.nersc.gov/cfs/plant/phytozome_bundle/Athaliana/Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz)
- [データセット個別のData Usage Policy](https://portal.nersc.gov/cfs/plant/phytozome_bundle/Athaliana/Athaliana_167_TAIR10.DataReleasePolicy.html)（2026-12-20確認、利用条件と指定引用文献は第5節参照）

なお、General Environment Lite v1.0の検証インスタンス上で、演習用ファイルは拡張子が `.fasta` であるもののgzip圧縮されていることを確認した。Salmonによるインデックス作成とD1の定量は正常に完了した。今回の配布ではファイル名・実体を変更せず、将来の形式統一を予定している（第7節参照）。

#### RNA-seqリード

元データは著者らが自らシーケンスしたものであり、DDBJ Sequence Read Archive（DRA）に公開登録済みであることを著者が確認した。演習では、このデータセットから前処理済みの6サンプルのリードを使用する。

- DRA Study：[DRP004823](https://ddbj.nig.ac.jp/resource/sra-study/DRP004823)
- 元データセット：DRR168786–DRR168794（9ラン）
- [関連するNIBBゲノムインフォマティクストレーニングコースの資料](https://github.com/nibb-gitc/gitc2020jun-rnaseq/wiki/case3)

| 元ラン | 実験条件・レプリケート（関連トレーニング資料に基づく） |
|---|---|
| [DRR168786](https://ddbj.nig.ac.jp/resource/sra-run/DRR168786) | 2D_rep1 |
| [DRR168787](https://ddbj.nig.ac.jp/resource/sra-run/DRR168787) | 2D_rep2 |
| [DRR168788](https://ddbj.nig.ac.jp/resource/sra-run/DRR168788) | 2D_rep3 |
| [DRR168789](https://ddbj.nig.ac.jp/resource/sra-run/DRR168789) | 4D_rep1 |
| [DRR168790](https://ddbj.nig.ac.jp/resource/sra-run/DRR168790) | 4D_rep2 |
| [DRR168791](https://ddbj.nig.ac.jp/resource/sra-run/DRR168791) | 4D_rep3 |
| [DRR168792](https://ddbj.nig.ac.jp/resource/sra-run/DRR168792) | 2D2L_rep1 |
| [DRR168793](https://ddbj.nig.ac.jp/resource/sra-run/DRR168793) | 2D2L_rep2 |
| [DRR168794](https://ddbj.nig.ac.jp/resource/sra-run/DRR168794) | 2D2L_rep3 |

元データはペアエンドで取得されたと関連トレーニング資料に記載されている。本書で使用するのは前処理済みのシングルエンドリードである。上表は元データセットの一覧であり、演習用のD1–D3、L1–L3と各ランとの対応、および具体的な前処理手順は未確認である。個別のDRAレコードとの再照合も今後必要に応じて行う。

演習用データの配布元は本書のGitHub Release `ch07-data-v1.0` である。

AMIでの動作検証時に調べたリード数は以下のとおりである。

| Sample | Condition | Number of reads |
|---|---|---:|
| D1 | Dark | 382,799 |
| D2 | Dark | 336,384 |
| D3 | Dark | 436,695 |
| L1 | Light | 485,913 |
| L2 | Light | 407,812 |
| L3 | Light | 382,669 |

リード長は51–76 bpである。

### 4.2 中間解析結果・変換済みデータ

| 収録ファイル | 内容・来歴 |
|---|---|
| `salmon_results/{D1,D2,D3,L1,L2,L3}/quant.sf` | 上記の演習用リード・参照配列を用いたSalmonの定量結果として収録したもの |
| `salmon_quant.txt` | 6サンプルのSalmon定量結果をまとめた推定カウント行列 |
| `tair.gaf` | Gene Ontology Consortium / TAIRによるシロイヌナズナのGOアノテーション（2025-07-22 releaseに対応すると判断）。詳細は[database-licenses.md](database-licenses.md) |
| `tair.gaf.gmt` | 上記GAFを演習用にGMTへ変換した派生データ。元データのCC BY 4.0条件を保持 |

GAFからGMTへの変換用スクリプトは `~/book-gi26/Ch07/scripts/gaf2gmt.rb` に収録している。

AMI作成後、6つの `quant.sf` と `salmon_quant.txt` はいずれもヘッダーを含め27,303行であることを確認した。また、GAFのデータ行数は226,264、GMTの行数は7,037であった。参考として、同一AMIの参照FASTAはSeqKitで27,416配列と計数された。定量結果との配列数の差の原因や、作成当時の参照配列・Salmonのバージョンの厳密な対応については別途必要に応じて確認する。

## 5. 元データの利用条件

### UniProt

UniProt Consortiumが著作権を持つデータベース部分には、Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) が適用される。収録したタンパク質配列・プロテオームを再利用する際には、UniProt Consortiumと該当するアクセッションを出典として示すこと。具体的な取得日・データベースリリースが判明した場合は追記する。

- [UniProt license](https://www.uniprot.org/help/license)
- [SIB UniProtKB resource](https://www.expasy.org/resources/uniprotkb)
- [NCBI PubChem data source: UniProt](https://pubchem.ncbi.nlm.nih.gov/source/15338)

### INSDC / NCBI

INSDC（DDBJ、ENA、GenBank）は、公開配列データの利用・再配布を制限しない方針を掲げている。NCBIもGenBankの利用・配布に独自の制限を設けていないが、提出者が権利を主張する場合があるとしており、すべてのデータが無条件にパブリックドメインであることを意味しない。

NCBI RefSeqを利用したものについては、RefSeqアクセッションと対応する元配列の出典、提供元の追加条件がある場合にはその条件を確認する。

- [INSDC data policy](https://www.insdc.org/policy/)
- [NCBI GenBank data usage](https://www.ncbi.nlm.nih.gov/genbank/about/)

### JGI Phytozome / TAIR10

収録した参照トランスクリプト配列は、JGI Phytozomeが提供するTAIR10の代表転写産物配列セットに由来する。

2026年12月20日、著者がデータセット固有の Data Usage Policy: Arabidopsis thaliana columbia TAIR10 の本文を確認した。同ポリシーには、公開データであること、および以下の指定文献を引用することが明記されている。

> This data set is public. Please cite the following publication

指定引用文献：

- Lamesch P. et al. The Arabidopsis Information Resource (TAIR): improved gene annotation and new tools. Nucleic Acids Research, 40(D1), D1202–D1210. [DOI: 10.1093/nar/gkr1090](https://doi.org/10.1093/nar/gkr1090)

確認した個別ポリシーには、追加の利用制限や再配布禁止の記載はない。JGIの一般的なデータポリシーでも、公開制限が解除されたデータは、その後の利用が可能とされている。今回確認したポリシーを根拠として、出典と指定文献を明示する方針とする。ただし、ポリシー本文には特定のCCライセンスや明示的な再配布許諾の記載はなく、公開データであることのみを根拠に包括的な再配布許諾を断定しない。

- [TAIR10 Data Usage Policy](https://portal.nersc.gov/cfs/plant/phytozome_bundle/Athaliana/Athaliana_167_TAIR10.DataReleasePolicy.html)
- [JGI Data Portal FAQ](https://sites.google.com/lbl.gov/data-portal-help/home/faq)
- [JGI Legacy Data Policy](https://jgi.doe.gov/sites/default/files/2025-01/Data%26Support_LegacyDataPolicy.pdf)

### 本書の演習用データと解析結果

本書のために用意した教材データおよび解析結果については、著者・提供元が定める利用条件を適用する。本AMIの教育目的の利用方針は、第三者のライセンス（CC BY 4.0など）によって認められる権利を変更・制限するものではない。

出典の明示と再配布の許諾は別の事項である。著者・第三者の権利関係が未確認のデータについて、ここで再配布を許諾するものではない。

## 6. 確定前の確認事項

| 項目 | 確認内容 |
|---|---|
| Ch01 `input.fa` | 著者が作成した練習用配列か |
| Ch01 `POC1B3.cds.fa` | BAE62808に対応する元の塩基配列アクセッション、取得元・CDS抽出方法 |
| Ch03 納豆菌の元リード | DRR463117が実際の第3章データに対応するか、提出者・引用情報 |
| Ch03 中間解析結果 | 必要に応じてアーカイブ内の第三者データ・データベースの同梱の有無 |
| Ch07 RNA-seqリード | 元データセット・作成者は確認済み。演習用6サンプルと9ランの個別対応、具体的な前処理は未確認 |
| Ch07 参照トランスクリプト | PhytozomeのTAIR10配布ファイル由来と確認済み。個別Data Usage Policyの本文確認済み（2026-12-20、公開データ・指定引用文献を第5節に記録）。代表転写産物の選定基準の詳細は未確認。gzip形式・Salmon動作確認済み（第7節）。他の配布物との照合は将来対応 |
| 本書独自の教材・結果 | 著者・権利者による配布方針を確定する |

特に第三者データの再配布条件はAMI公開前に確認する。

## 7. データ品質・互換性の確認記録

### Ch07-REF-01：参照トランスクリプトの拡張子と実際の圧縮形式の不一致

- 登録日：2026-12-19
- 確認・対応日：2026-12-20
- 状態：General Environment Lite v1.0について動作確認・Wikiへの注記を完了。今回のAMIではファイルを変更せず、将来的に形式を統一する予定。
- 対象：`Athaliana_transcript_ref.fasta`
- 問題：拡張子は非圧縮FASTAを示すが、実体はgzip圧縮されている。
- 関連配布物：第7章専用AMI（`ami-0d550c105bec28f24`）、General Environment Lite v1.0（`ami-0030e3278d8cb15b5`）、GitHub Release `ch07-data-v1.0`。

#### 検証結果

General Environment Lite v1.0から起動した検証インスタンス上で以下を確認した。

| 項目 | 結果 |
|---|---|
| ファイル形式 | gzip圧縮データ（`file` およびマジックバイト `1f 8b 08 08` で確認） |
| ファイルサイズ | 約13 MB（圧縮時） |
| 元のファイル名（gzipヘッダー） | `Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa` |
| Salmon | 1.10.3 |
| インデックス作成 | 成功 |
| D1サンプルの発現定量 | 成功（`quant.sf` はヘッダーを含め27,303行、27,302転写産物。既存のD1定量結果と行数が一致） |

検証対象のSHA-256（圧縮状態のファイル）：

```text
ee62dd1b24543973ada18b074fd53281dbc9d99c2964da2dd47fd7f6353972be  Athaliana_transcript_ref.fasta
```

今回の確認は、Salmonが現行のファイルをそのまま処理できることを示す。他の配布物とのバイト単位の一致、gzip整合性テストの出力、転写産物IDの集合・定量値の完全一致および他のツールとの互換性については、本確認では確定していない。

#### 対応方針

General Environment Lite v1.0ではファイル名および圧縮状態を維持する。Salmonによる本書の解析手順は変更しない方針とし、著者が[第7章の演習ガイド・7.5.3 Salmonによる発現量推定](https://github.com/shujishigenobu/book-gi26/wiki/Ch07-ex#753-salmon-%E3%81%AB%E3%82%88%E3%82%8B%E7%99%BA%E7%8F%BE%E9%87%8F%E6%8E%A8%E5%AE%9A)にファイル形式についての注記を追加した（2026-12-20）。

将来の教材・AMIの改訂時に、他の配布物の実ファイル形式と内容の照合、ファイル名と圧縮形式の統一、必要に応じた関連コマンド・チェックサム・版情報の更新と再検証を行う。
