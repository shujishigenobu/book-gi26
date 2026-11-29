
# 1.1.2 配列操作の練習

本書で使用する配列ファイル `input.fa` を用いて、SeqKitの基本操作を試す。

## 1. FASTAファイルの内容を表示して確認する

```bash
cat input.fa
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

