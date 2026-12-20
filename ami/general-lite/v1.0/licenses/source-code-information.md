# Source code information / ソフトウェアのソースコード情報

対象：`book-gi26-general-lite-v1.0-261220`  
AMI ID：`ami-0030e3278d8cb15b5`（東京リージョン / ap-northeast-1）  
版：v1.0  
更新日：2026-12-20

## 1. ソフトウェアの構成と利用条件

本AMIは、書籍『ゲノムインフォマティクス入門』（ISBN 9784621313329）の学習用環境として、Ubuntu Linuxに既存の解析ソフトウェアを組み合わせたものである。主にMiniforge / Conda（conda-forge、Bioconda）およびUbuntuのAPTを用いてインストールしたソフトウェアを収録している。

AMIの作成者が独自に第三者のソフトウェアのソースコードを改変してビルドしたものではなく、各配布元が提供するパッケージを利用している。ただし、各パッケージには配布元によるパッチやビルド時の変更が含まれる場合がある。

各ソフトウェアの著作権はそれぞれの権利者に帰属し、その利用、改変、再配布には各ソフトウェアのライセンスが適用される。本AMIの学習目的という提供方針は、第三者のライセンスによって認められる権利を制限するものではない。

## 2. パッケージ一覧とビルド情報

収録ソフトウェアのバージョン、ビルド番号、ライセンスおよび取得元について、以下の資料を提供する。

| ファイル | 内容 |
|---|---|
| [conda-licenses.tsv](conda-licenses.tsv) | Conda環境ごとのパッケージ名、バージョン、ビルド番号、ライセンスのメタデータ |
| [conda-source-manifest.tsv](conda-source-manifest.tsv) | ビルドレシピに基づくソースコード取得先、チェックサム、Git参照等 |
| [environments/](../environments/) | Conda環境の定義、パッケージ一覧、明示的なインストール仕様、APTパッケージ一覧 |

Condaパッケージはbase環境を含め、パッケージ名・バージョン・ビルド番号の重複を除くと831件である。全831件のビルドレシピを回収し、800件のレシピからソース取得情報を抽出した。明示的なソース項目のない31件には、メタパッケージや親レシピを共有する分割パッケージ等が含まれる。

ソースマニフェストはソースコード取得情報の一覧であり、各ライセンスが要求する完全な対応ソースコード（Corresponding Source）そのものではない。実際に収集したソースアーカイブ、ビルドレシピ、パッチ、ライセンス文書等は第3節の資料にまとめている。

## 3. ソースコード・ライセンス資料の入手方法

本AMIに対応するソースコードおよびライセンス関連資料の配布先は、書籍のGitHubリポジトリの以下のReleaseである。

**[General Environment Lite v1.0 — Source code and license materials](https://github.com/shujishigenobu/book-gi26/releases/tag/ami-general-lite-v1.0)**

Release tag：`ami-general-lite-v1.0`

以下の12アーカイブとSHA-256チェックサム一覧を本Releaseで提供する。

### 3.1 配布ファイル

ファイル名にはすべて `book-gi26-general-lite-v1.0-` という接頭辞が付く。各リンクは対応するRelease assetを指す。

| アーカイブ | 収録内容 |
|---|---|
| [conda-metadata.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-conda-metadata.tar.gz) | Conda全831ビルドのレシピ、パッチ、取得できたライセンス文書およびパッケージメタデータ |
| [class-b-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-class-b-sources.tar.gz) | 主要なコピーレフト等の対象パッケージについて一括収集したソースコード（263種類のソースファイル）および関連情報 |
| [gpl2-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-gpl2-sources.tar.gz) | GPL v2・LGPL v2.1限定と整理した8ビルドのソース、レシピ、パッチ、ライセンス文書 |
| [special-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-special-sources.tar.gz) | 個別対応を要した8ビルド（AUGUSTUS、qvalue、libidn2、MUMmer、GNU Parallel等）のソースおよび関連情報 |
| [osl-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-osl-sources.tar.gz) | RepeatMasker、RepeatModeler、RMBlastのソースおよび関連情報 |
| [openjdk-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-openjdk-sources.tar.gz) | OpenJDK 25.0.1+8のソース、Condaレシピ、JDKのライセンス文書、同梱DejaVuフォントの配布資料 |
| [sra-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-sra-sources.tar.gz) | SRA Toolkit 3.4.1およびNCBI VDB 3.4.1の上流ソースと関連ライセンス資料 |
| [pplacer-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-pplacer-sources.tar.gz) | pplacer v1.1.alpha19のソース（Gitのコミットおよびサブモジュール情報を含む） |
| [rocky-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-rocky-sources.tar.gz) | CondaのLinux sysroot・カーネルヘッダー関連の調査で収集したRocky Linux glibc、kernelのソースRPM（AMIのUbuntuカーネルとは別） |
| [additional-sources.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-additional-sources.tar.gz) | ライセンス・著作権表示の補完調査で追加取得したソース |
| [license-supplement.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-license-supplement.tar.gz) | 別個のライセンスファイルがないパッケージを対象としたライセンス・著作権表示の候補資料および確認記録 |
| [ubuntu-license-bundle.tar.gz](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/book-gi26-general-lite-v1.0-ubuntu-license-bundle.tar.gz) | AMI作成時のAPTパッケージ一覧、著作権・ライセンス文書、対応するソースパッケージのバージョンと取得先情報 |

チェックサム一覧：[`SHA256SUMS`](https://github.com/shujishigenobu/book-gi26/releases/download/ami-general-lite-v1.0/SHA256SUMS)

### 3.2 ダウンロードとチェックサムの確認

必要なアーカイブをReleaseからダウンロードする。すべてのアーカイブと `SHA256SUMS` を同じディレクトリに保存した場合、次のコマンドで整合性を確認できる。

Linux：

```bash
sha256sum -c SHA256SUMS
```

macOS：

```bash
shasum -a 256 -c SHA256SUMS
```

対象ファイルについて `OK` が表示されれば、チェックサムが一致している。

### 3.3 Ubuntu / APTのソース情報

**Ubuntu / APT：** AMI作成時の695バイナリパッケージについて著作権・ライセンス文書を収集した。455種類のソースパッケージ（パッケージ名とバージョンの組合せ）に対応する1,395件のソースファイル情報を、`ubuntu-license-bundle` 内の `apt-source-file-manifest.tsv` に記録している。通常のAPTインデックスで該当バージョンを確認できない5ソースパッケージについては、Launchpadに同一バージョンのソース記述ファイル（.dsc）を確認した。

このアーカイブはUbuntuの全ソースコードを格納したものではない。該当バージョンのソース取得先を案内する資料であり、ファイル名、取得先URL、利用できるチェックサム等を収録している。

**最終公開AMIの構成：** 公開版ではSnapパッケージ、snapdおよびAmazon SSM Agentを収録していない。Ubuntu/APT関連資料はsnapd削除前に収集したものであり、695件のバイナリパッケージの情報を保持している。最終公開AMIのAPTパッケージ数は694件である。

上流の参照先：

- [conda-forge](https://conda-forge.org/)
- [Bioconda](https://bioconda.github.io/)
- [Ubuntu Packages](https://packages.ubuntu.com/)
- [Launchpad — Ubuntu](https://launchpad.net/ubuntu)
- [Ubuntuの知的財産権ポリシー](https://ubuntu.com/legal/intellectual-property-policy)

## 4. ライセンス情報の補足と確認範囲

Condaのライセンス一覧は配布パッケージのメタデータに基づく。表記が曖昧な場合や複数のライセンスが適用される場合には、該当するソフトウェアや構成要素の正式なライセンス文書を参照されたい。

- HTML::Tagset：収録版3.24の[上流README](https://metacpan.org/dist/HTML-Tagset/view/README.md)を参照。
- Mozilla::CA：[上流のライセンス情報](https://metacpan.org/pod/Mozilla::CA)を参照。収録版（20261204）の正確な条件は照合を要する。
- UCSC file-format utilities（faToTwoBit、twoBitInfo、twoBitToFa、wigToBigWig）：[UCSCのライセンス方針](https://genome.ucsc.edu/license/)では、この種のファイル形式変換ツールはMITライセンスの対象とされる。収録ビルドの版固有の条件は別途確認を要する。
- RMBlast：[開発元のライセンス情報](https://repeatmasker.org/rmblast/)を参照。Open Software License 2.1と記録されている。

本AMIのために収集したソースアーカイブは、取得元のレシピやチェックサムに基づく資料である。パッケージによっては、親レシピとの対応、同梱の第三者コード、ビルドに用いた変更、著作権表示等に追加確認が必要なものがある。ライセンス補完資料には確認候補も含まれ、すべてが個々のパッケージに適用される正式なライセンス文書と確定したものではない。

特に、GPL/LGPLの各バージョンに応じた対応ソースの提供条件、OSL 2.1の配布条件、Ubuntuの過去版のソースアクセスについては、資料の収集・公開だけで全要件への適合が確定するわけではない。本書の配布元による確認の記録として、収集済みの資料と未確認事項を区別している。本文書は全収録ソフトウェアについてのライセンス適合を保証するものではない。

データベースおよび演習データの出典・利用条件については、以下の別文書を参照されたい。

- [database-licenses.md](database-licenses.md)
- [data-provenance.md](data-provenance.md)

## 5. 問い合わせ

ソースコード、ライセンス文書、著作権表示の不足、または取得先のリンク切れ等については、書籍の[オンラインサポートリポジトリ](https://github.com/shujishigenobu/book-gi26)の[Issues](https://github.com/shujishigenobu/book-gi26/issues)（または同リポジトリに案内される連絡方法）を通じて問い合わせられたい。

その際、AMIの名称・AMI IDおよび対象ソフトウェアの名称、バージョン、必要に応じてCondaのビルド番号を明記いただきたい。

---

## English summary

This AMI (`book-gi26-general-lite-v1.0-261220`, `ami-0030e3278d8cb15b5`, Tokyo region) is an educational computing environment for the textbook *ゲノムインフォマティクス入門* (ISBN 9784621313329) by Shuji Shigenobu. It combines existing Ubuntu and Conda software packages. Third-party software remains subject to its respective licenses. The educational purpose of the AMI does not restrict rights granted under those licenses.

Source archives, build recipes, patches, collected license and copyright notices, and source-location manifests are organized in 12 archives, accompanied by `SHA256SUMS`, at the following distribution location:

**[GitHub Release: ami-general-lite-v1.0](https://github.com/shujishigenobu/book-gi26/releases/tag/ami-general-lite-v1.0)**

See section 3 for the archive list and checksum verification instructions.

The Conda metadata covers 831 distinct package builds. The Ubuntu bundle covers 695 binary packages and records source file locations for 455 distinct source package/version pairs. The final AMI does not include Snap packages, snapd or Amazon SSM Agent. The Ubuntu bundle preserves the original records collected before snapd was removed; the final AMI contains 694 APT binary packages. The Ubuntu bundle is not a complete local mirror of all corresponding sources.

These materials distinguish collected source code from source-location information and license-notice candidates. Some package-specific source, notice and redistribution requirements remain subject to review; the availability of these materials is not a certification of complete corresponding-source coverage or license compliance.

For questions about source availability, missing notices or broken links, please use the [support repository](https://github.com/shujishigenobu/book-gi26) and its [issue tracker](https://github.com/shujishigenobu/book-gi26/issues), where available. Please identify the AMI, package version and build identifier when applicable.
