# Database attribution and licenses / データベースの出典とライセンス

対象：book-gi26-general-lite-v1.0  
整理日：2026-12-19

『ゲノムインフォマティクス入門』（ISBN 9784621313329）の演習用AMIに収録した主要な解析用データベースについて、出典、バージョンおよびライセンスを示す。

各データベースはそれぞれの権利者のライセンスに従って利用する。本AMIの教育目的の利用方針は、第三者のライセンスが認める権利を変更・制限するものではない。

## 1. Bakta database

- Creator / 作成者：Oliver Schwengers
- Version：6.0 (light), 2025-02-24
- Location：`~/bakta-db/db-light/`
- License：Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- Dataset：Oliver Schwengers (2025), Bakta database, version 6.0, Zenodo. [DOI: 10.5281/zenodo.14916843](https://doi.org/10.5281/zenodo.14916843)
- License metadata：[NLM Dataset Catalog](https://datasetcatalog.nlm.nih.gov/dataset?q=0002168482)
- Software publication：[DOI: 10.1099/mgen.0.000685](https://doi.org/10.1099/mgen.0.000685)

Baktaの公式lightデータベースを収録している。AMIではAMRFinderPlusのデータベースを別途更新している（次節参照）。Bakta本体のソフトウェアライセンスとは区別すること。元データベースに含まれる第三者由来の情報については、該当する権利表示・利用条件も保持する。

## 2. NCBI AMRFinderPlus database

- Creator / 作成者：National Center for Biotechnology Information (NCBI)
- Versions：2024-12-18.1（Bakta DB付属版）、2026-10-29.1（更新版、`latest`）
- Location：`~/bakta-db/db-light/amrfinderplus-db/`
- License：U.S. Government work / Public domain notice
- Official site：[NCBI AMRFinderPlus](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/)
- License notice：[NCBI AMRFinderPlus LICENSE](https://github.com/ncbi/amr/blob/master/LICENSE)
- Citation：[Feldgarden et al. (2019), DOI: 10.1128/AAC.00483-19](https://doi.org/10.1128/AAC.00483-19)

AMIでは更新版も収録し、`latest` は更新版を指す。

## 3. BUSCO lineage datasets

- Creator / 作成者：BUSCO / OrthoDB project, Zdobnov laboratory
- Version：OrthoDB v12.2（dataset_version 01、2026-05-22）
- Datasets：`bacteria_odb12.2`、`bacillus_odb12.2`
- Location：`~/busco_downloads/lineages/`
- License：Creative Commons Attribution-NoDerivatives 4.0 International ([CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/))
- Official site and license：[BUSCO](https://busco.ezlab.org/)
- Citation：Tegenfeldt F. et al. (2025). OrthoDB and BUSCO update: annotation of orthologs with wider sampling of genomes. Nucleic Acids Research 53, D516–D522. [DOI: 10.1093/nar/gkae987](https://doi.org/10.1093/nar/gkae987)

公式データセットをそのまま利用する方針で収録している。改変したデータセットの再配布はライセンス上認められていない。BUSCO本体（MIT）とデータセットのライセンスは異なる。

## 4. Dfam

- Creator / 作成者：Dfam Consortium
- Version：4.0 (2026-05-22)
- Location：`~/dfam-db/Dfam_4.0/`
- License：Creative Commons Zero ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/))
- Official site and license：[Dfam About](https://dfam.org/about)
- Citation：Storer J. et al. (2021). The Dfam community resource of transposable element families, sequence models, and genome annotations. Mobile DNA 12, 2. [DOI: 10.1186/s13100-020-00230-y](https://doi.org/10.1186/s13100-020-00230-y)

収録ファイル：

- `dfam40.0.h5`（root）
- `dfam40.curated.consensus.0.h5`（curated consensus, partition 0）

公式配布ファイルの一部のみを選択して収録している。検証時のFamDB出力では30,659のconsensus sequences、HMMは0件であり、Dfam全体を収録したものではない。

## 5. Gene Ontology annotation data (Arabidopsis thaliana)

- Creators / 作成者：Gene Ontology Consortium (GOC)、The Arabidopsis Information Resource (TAIR)
- Release：2025-07-22（GAF生成日：2025-07-24、書籍収録時の記録）
- Location：`~/book-gi26/Ch07/data/`
- License：Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- License and citation policy：[GO citation policy and license](https://geneontology.org/page/use-and-license)
- Archived annotation list：[GO release 2025-07-22](https://release.geneontology.org/2025-07-22/products/pages/downloads.html)
- Dataset：[Gene Ontology Data Archive, release 2025-07-22, DOI: 10.5281/zenodo.16423886](https://doi.org/10.5281/zenodo.16423886)

| File | Description / 内容 |
|---|---|
| `tair.gaf` | GAF 2.2形式のGOアノテーション（原データを保持） |
| `tair.gaf.gmt` | 上記GAFを演習用Rubyスクリプト `gaf2gmt.rb` でGMT形式に変換したデータ |

GMTは本書の演習用に作成した派生データである。元データの出典とライセンスは引き続き適用される。

収録GAFのデータ行数は226,264であり、上記の公式アーカイブの掲載件数と一致する。収録ファイルのSHA-256は以下のとおり（第7章AMIとの一致を確認済み。公式アーカイブとのバイト単位の照合は未実施）。

```text
ce744c2b171bfb8e756de1cd34d827802d59f12cddf97d0d4a194c23a4f358bb  tair.gaf
```

なお、`GI-R` 環境に収録したBioconductorの `GO.db` 3.20.0は、このGAFファイルとは別のデータパッケージである。パッケージライセンスはArtistic-2.0であり、収録されたGO由来の情報についてはGOCの出典を併せて示す。

- [Bioconductor 3.20: GO.db](https://bioconductor.org/packages/3.20/data/annotation/html/GO.db.html)

## 6. 今回のAMIに収録していないデータベース

eggNOG-mapper 2およびKofamScanの実行ソフトウェアは収録しているが、それぞれの大容量参照データベースは収録していない。利用者が別途取得する場合は、提供元の利用条件に従うこと。

## 7. 本文・演習用データとの区別

本ファイルは主要な解析用データベースの出典・ライセンス情報を整理したものであり、AMI内の全ファイルについての権利確認を宣言するものではない。

第1章、第3章、第7章の入力配列・FASTQ、配布済み解析結果などの個別データは、別途データの出典と再配布条件を確認・整理する。CondaおよびUbuntuのソフトウェアパッケージについては、別途ソフトウェアのライセンス資料を参照すること。
