# my-traffic-stats-view

GitHub トラフィック分析ダッシュボード

## 📊 ダッシュボードを表示

👉 **[ダッシュボードを開く](https://ynoda714.github.io/my-traffic-stats-view/)**

このダッシュボードは、ynoda714 が管理する GitHub リポジトリのトラフィック統計（ビュー数、クローン数）を毎日自動集計して表示します。

### 表示対象リポジトリ
- [AnyNMR-matlab](https://github.com/ynoda714/AnyNMR-matlab) — Bruker / Varian / JEOL の NMR 生データの読み込みと解析
- [AnyResearch-matlab](https://github.com/ynoda714/AnyResearch-matlab) — OpenAlex と arXiv を使った研究動向分析と文献収集
- [EasyMolKit-matlab](https://github.com/ynoda714/EasyMolKit-matlab) — RDKit を使ったケモインフォマティクス公開論文の再現
- [ElabftwKit-matlab](https://github.com/ynoda714/ElabftwKit-matlab) — 装置の出力ファイルを eLabFTW の構造化レコードに変換（非公式）

### 更新頻度
毎日 00:30 JST（UTC 15:30）に自動更新

---

### 📈 ダッシュボードについて

ダッシュボードには以下の情報が表示されます：

1. **サマリーと累積クローン数**
   - 全体の合計値と、リリース時期を重ねた累積推移

2. **リポジトリ別の集計と月別クローン数**
   - 各リポジトリの合計、最新リリース、月ごとの推移

3. **日別トラフィック（折りたたみ）**
   - ビュー数とクローン数の日別推移

### 🔧 技術情報

- **表示エンジン**: Vega-Lite
- **公開方式**: GitHub Pages
- **データ源**: [my-traffic-stats](https://github.com/ynoda714/my-traffic-stats)
- **更新タイミング**: 毎日 UTC 15:30（JST 00:30）

---

[English / 英語](../README.md)
