# 異種BIM環境における知識グラフ駆動型の自動ベイズ快適性評価フレームワーク

**Original Title**: *A Knowledge Graph-Driven Frame-work for Automated Bayesian Comfort Assessment in Heterogeneous BIM Environments*

> **💡 一言要約**: BIMとAIで建物の快適性を確率的に自動予測

| 項目 | 内容 |
|---|---|
| **著者** | A Kirillov, A Carbonari, N Forcada, M Casals |
| **掲載誌** | SASBE and DFBI Conference Series 2026 |
| **アラートキーワード** | bayesian network |
| **PDF** | [https://2027.sasbe.net/index.php/conference/article/download/27072/66](https://2027.sasbe.net/index.php/conference/article/download/27072/66) |
| **原文リンク** | [https://2027.sasbe.net/index.php/conference/article/download/27072/66](https://2027.sasbe.net/index.php/conference/article/download/27072/66) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データ連携と不確実性の壁</b><br/>──────────────────────────────<br/>異なるBIM形式間の統合が難しく、人の感覚という不確実な要素を扱いきれなかった。"]
    S2["<b>【2. 本研究の着眼点】 知識グラフによる構造化</b><br/>──────────────────────────────<br/>BIMの物理データを知識グラフ化し、推論モデルに物理的根拠を与えるハブとして利用。"]
    S3["<b>【3. 技術的な新規性】 分離型ベイズ推論モデル</b><br/>──────────────────────────────<br/>グラフ構造と確率推論を分離し、建物の物理的関係に基づいた正確な確率計算を可能にした。"]
    S4["<b>【4. 新規性による優位性】 柔軟で高度な快適性評価</b><br/>──────────────────────────────<br/>不完全なデータからでも、居住者の快適性を確率的に自動評価する仕組みを確立した。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

BIMから構築された知識グラフを建物の構造的表現として活用し、独立したベイズネットワークに物理的証拠を供給することで、確率的な快適性評価を自動化するフレームワークを提案しています。不確実性の高い居住者の快適性を、建物の物理データと統合して推論できるのが特徴です。

## ❓ どんな問題に取り組んだか

多様な形式が混在するBIM環境では、建物の物理データと居住者の快適性を一貫して結びつける客観的な手法が不足していました。また、人間の快適性は主観的で不確実性が高いため、従来の決定論的な評価では正確な把握が困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

BIMから抽出した知識グラフを、確率推論を行うベイズネットワークの「入力根拠」として分離・連携させた点が独創的です。これにより、建物の複雑な物理的関係性を保持したまま、データの欠落や不確実性を考慮した高度な快適性予測が可能になりました。異種のBIMデータが混在する環境でも柔軟に動作する汎用性の高い構造を実現しています。

## 🎓 大学1年生向けの解説

建物の中の快適さは、温度や湿度だけでなく、様々な要因が複雑に絡み合って決まります。この研究では、建物の設計図（BIM）を「情報の地図（知識グラフ）」に変換し、それを確率を計算するAI（ベイズネットワーク）に読み込ませる仕組みを作りました。これにより、「この部屋の人はどのくらい快適と感じるか」を、バラバラな形式のデータからでも賢く予測できるようになります。
