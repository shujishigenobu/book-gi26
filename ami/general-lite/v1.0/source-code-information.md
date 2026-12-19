# Source code information / ソフトウェアのソースコード情報

対象：`book-gi26-general-lite-v1.0`  
AMI ID：`ami-0c374c0be099c1670`（東京リージョン）  
整理日：2026-12-19  
状態：公開準備中（第4節の提供先・提供条件を確定後に公開用文書とする）

## 1. ソフトウェアの構成と利用条件

本AMIは、書籍『ゲノムインフォマティクス入門』（ISBN 9784621313329）の学習用環境として、Ubuntu Linuxに既存の解析ソフトウェアを組み合わせたものである。主にMiniforge / Conda（conda-forge、Bioconda）およびUbuntuのAPTを用いてインストールした。

AMIの作成者が独自にソフトウェアのソースコードを改変してビルドしたものではなく、各配布元が提供するパッケージを利用している。ただし、各パッケージには配布元によるパッチやビルド時の変更が含まれる場合がある。

各ソフトウェアの著作権はそれぞれの権利者に帰属し、その利用、改変、再配布には各ソフトウェアのライセンスが適用される。本AMIの学習目的という提供方針は、第三者のライセンスによって認められる権利を制限するものではない。

## 2. パッケージ一覧とビルド情報

収録ソフトウェアのバージョン、ビルド番号、ライセンスおよび取得元について、以下のファイルを提供する。

| ファイル | 内容 |
|---|---|
| [conda-licenses.tsv](conda-licenses.tsv) | Conda環境ごとのパッケージ名、バージョン、ビルド番号、ライセンスのメタデータ |
| [conda-source-manifest.tsv](conda-source-manifest.tsv) | ビルドレシピに基づくソースコード取得先、チェックサム、Git参照、パッチ等の情報 |
| [environments/](../environments/) | Conda環境の定義、パッケージ一覧、明示的なインストール仕様、APTパッケージ一覧 |

Condaパッケージはbase環境を含め、パッケージ名・バージョン・ビルド番号の重複を除くと831件である。すべてのビルドレシピを回収している。ソース情報のマニフェストは、そのうち800件のレシピからソース情報を抽出した結果であり、ソース項目のない31件については、メタパッケージ、分割パッケージ等の来歴を必要に応じて確認する。

マニフェストはソースコード取得情報の一覧であり、各ライセンスが要求する完全な対応ソースコード（Corresponding Source）そのものではない。

## 3. ライセンス情報の補足

Condaのライセンス一覧は配布パッケージのメタデータに基づく。正式な利用条件は該当バージョンのソフトウェアに付属するライセンス文書を参照されたい。

以下の曖昧な表記について追加確認を行っている。

- HTML::Tagset 3.24（`perl-html-tagset`）：[Artistic License 2.0](https://metacpan.org/dist/HTML-Tagset/view/README.md)。
- Mozilla::CA（`perl-mozilla-ca`）：[上流のライセンス情報](https://metacpan.org/pod/Mozilla::CA)はMPL 2.0。収録バージョン20261204の文書は最終照合を要する。
- UCSC file-format utilities（faToTwoBit、twoBitInfo、twoBitToFa、wigToBigWig）：[UCSCのライセンス方針](https://genome.ucsc.edu/license/)では、この種のファイル形式変換ツールはMITライセンスの対象。BLATやLiftOverは収録していない。
- RMBlast：[開発元のライセンス情報](https://repeatmasker.org/rmblast/)によるとOpen Software License 2.1。

データベースおよび演習データの利用条件は、それぞれ[database-licenses.md](database-licenses.md)、[data-provenance.md](data-provenance.md)を参照されたい。

## 4. ソースコードとライセンス文書の入手方法

Condaパッケージの元の取得先、ソースコードの取得情報は第2節の資料に記録している。APTパッケージについてはUbuntuのパッケージ配布元を参照する。

- [conda-forge](https://conda-forge.org/)
- [Bioconda](https://bioconda.github.io/)
- [Ubuntu package archive](https://packages.ubuntu.com/)

本AMIの配布に際しては、各ライセンスの要件に従い、必要なライセンス文書、著作権表示および対応ソースコードを提供する。

**公開準備中の項目（確定後に本節を更新する）**

- `conda-metadata.tar.gz`：全831ビルドのレシピ、パッチ、取得できたライセンス文書等のアーカイブ。回収済みの資料を用いて公開先を確定する。
- GPL、LGPL、AGPL、MPL等の条件に応じた、対応ソースコードの提供先および入手方法。
- Ubuntu / APT収録パッケージの対応ソース情報。
- 付属ライセンス・著作権表示で不足するものの補完。

上記の提供先が確定するまでは、本節は配布の完了や全ライセンス要件への適合を宣言するものではない。

## 5. 問い合わせ

本AMIのソフトウェアの出典、ライセンス表記、対応ソースコードの入手等に関する問い合わせ窓口は、書籍の[オンラインサポートリポジトリ](https://github.com/shujishigenobu/book-gi26)を通じて案内する（公開時に連絡方法を確定する）。

ソースコードおよび第三者のソフトウェアには、それぞれのライセンス条件が適用される。

---

## English summary

This AMI is an educational computing environment for the textbook 『ゲノムインフォマティクス入門』 (ISBN 9784621313329), assembled from existing Ubuntu and Conda software packages.

The package inventory and source manifest above document the installed package versions, build identifiers, reported licenses, upstream source locations, checksums, and build-related information where available. The source manifest is not itself a distribution of complete corresponding source code.

Third-party software remains subject to its respective licenses. The educational-use policy of the AMI does not restrict rights granted by those licenses.

**Release preparation:** the distribution locations for license notices, build metadata and corresponding source code are being finalized. This document will be updated before public distribution to specify the applicable access arrangements. Contact details will be specified via the [support repository](https://github.com/shujishigenobu/book-gi26) before release.
