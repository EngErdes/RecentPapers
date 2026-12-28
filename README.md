# 多言語における女性蔑視表現の特定：2段階のクラス均衡型ハイブリッド深層学習フレームワーク

**Original Title**: *Multilingual Misogynistic Language Identification: A Two-Stage Class-Balanced Hybrid Deep Learning Framework*

> **💡 一言要約**: AIで多言語の女性蔑視を根絶する革新的な2段階アプローチ

| 項目 | 内容 |
|---|---|
| **著者** | D Negi, C Arya, H Maheshwari |
| **掲載誌** | 2026 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://assets-eu.researchsquare.com/files/rs-11235667/v1_covered_77e8f643-3ff2-4c72-9874-fe909567e326.pdf?c=1798110812](https://assets-eu.researchsquare.com/files/rs-11235667/v1_covered_77e8f643-3ff2-4c72-9874-fe909567e326.pdf?c=1798110812) |
| **Git リポジトリ** | [https://github.com/rewire-online/edos](https://github.com/rewire-online/edos) |
| **原文リンク** | [https://www.researchsquare.com/article/rs-11235667/latest.pdf](https://www.researchsquare.com/article/rs-11235667/latest.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データ不均衡の壁</b><br/>──────────────────────────────<br/>蔑視表現のデータが少なく、AIが正常な投稿ばかりを学習してしまう"]
    S2["<b>【2. 本研究の着眼点】 2段階の階層的処理</b><br/>──────────────────────────────<br/>有無の判定と詳細な分類を分け、それぞれに最適な補正を行うアイデア"]
    S3["<b>【3. 技術的な新規性】 LLMによるデータ拡張</b><br/>──────────────────────────────<br/>SMOTEや逆翻訳に加え、LLMを活用して高品質な学習データを擬似生成"]
    S4["<b>【4. 新規性による優位性】 多言語での高精度化</b><br/>──────────────────────────────<br/>希少な言語や複雑な蔑視タイプでも、従来手法を凌駕する識別性能を達成"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

多言語での女性蔑視表現を特定するために、データの不均衡問題を解決する2段階のハイブリッド深層学習フレームワークを提案した研究です。埋め込み空間でのデータ合成やLLMを活用したデータ拡張を組み合わせることで、希少な表現を含む複雑な分類において高い精度を実現しました。

## ❓ どんな問題に取り組んだか

インターネット上の女性蔑視表現は多様な言語に及びますが、学習データにおいて蔑視表現の割合が極端に少ない「クラス不均衡」が、検出精度の低下を招いていました。特に、特定の攻撃タイプなどの詳細な分類ではデータ不足が顕著であり、既存のモデルでは正確な判別が困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の最大の特徴は、バイナリ分類と詳細分類の各フェーズで異なる不均衡対策を適用する「階層的アプローチ」にあります。先行研究とは異なり、埋め込み空間でのSMOTE、多言語逆翻訳、そしてLLM（大規模言語モデル）による支援を統合した段階的なデータ補強スキームを導入しました。これにより、情報の損失を抑えつつ、言語の壁を越えて極めて希少な蔑視表現のパターンを正確に学習させることに成功しました。

## 🎓 大学1年生向けの解説

SNSなどで女性を傷つける言葉を見つけるAIを作る際、実は「悪い言葉のデータ」自体が少なくてAIがうまく学習できないという問題があります。この研究では、足りないデータをAI自身に作らせたり、重要なデータに重みを付けて計算したりする特別な工夫をしました。具体的には、大まかな判別と細かい判別の2つのステップに分け、最新のAI技術を使ってデータを補うことで、世界中のいろいろな言葉で書かれた誹謗中傷を正しく見つけられるようにしました。これにより、より安全なネット環境を作ることが期待されています。
