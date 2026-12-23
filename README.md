# 一般化エントロピーに基づく相互情報量とベイズネットワークを用いた株式・為替・金市場の相互依存関係の調査

**Original Title**: *Investigating the Mutual Information Content of Stock, Foreign Exchange, and Gold Markets Using Generalized Entropy-Based Mutual Information and Bayesian …*

> **💡 一言要約**: 市場間のつながりを情報理論とAIで解き明かす

| 項目 | 内容 |
|---|---|
| **著者** | MJ Tavakoli, A Noorbakhsh |
| **掲載誌** | Quarterly Journal of Securities Exchange 2026 |
| **アラートキーワード** | bayesian network |
| **PDF** | [https://journal.seo.ir/jufile?ar_sfile=13495](https://journal.seo.ir/jufile?ar_sfile=13495) |
| **原文リンク** | [https://journal.seo.ir/jufile?ar_sfile=13495](https://journal.seo.ir/jufile?ar_sfile=13495) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 複雑な非線形関係の看過</b><br/>──────────────────────────────<br/>従来の線形分析では市場間の複雑な相互作用を正確に把握できなかった"]
    S2["<b>【2. 本研究の着眼点】 情報理論と因果推論の融合</b><br/>──────────────────────────────<br/>エントロピーによる不確実性の測定とベイズネットによる構造分析を統合"]
    S3["<b>【3. 技術的な新規性】 一般化相互情報量の採用</b><br/>──────────────────────────────<br/>一般化エントロピーを用いることで多様な依存構造を定量化する手法を開発"]
    S4["<b>【4. 新規性による優位性】 市場間波及の精密な可視化</b><br/>──────────────────────────────<br/>市場間の依存度の大きさとその方向性を高い精度で特定することに成功"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

本研究は、一般化エントロピーを用いた相互情報量とベイズネットワーク分析を組み合わせることで、株式、外国為替、金市場の間の複雑な相互依存関係を解明しました。分析を通じて、各市場間での情報の伝達量とその構造的な依存の強さを定量的に明らかにしています。

## ❓ どんな問題に取り組んだか

従来の金融市場分析では、市場間の線形な関係のみに焦点を当てることが多く、複雑で非線形な依存構造を十分に捉えきれないという課題がありました。特に、不確実性が高い状況下での市場間の情報波及プロセスを正確に評価する手法が不足していました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、一般化エントロピーに基づく相互情報量とベイズネットワークを統合し、市場間の依存性を多角的かつ精密にモデル化した点にあります。先行研究では困難だった「情報の不確実性」を考慮した非線形な相関の抽出を実現し、どの市場が他の市場に強い影響を与えているかを構造的に示しました。これにより、金融市場のネットワーク構造における因果的な依存関係の強さを定量化する新しい枠組みを提示しています。

## 🎓 大学1年生向けの解説

この研究は、「株」「為替」「金」という3つの大きな投資先が、お互いにどう影響し合っているかを数学を使って調べたものです。例えば、株が値下がりしたときに為替や金がどう動くかといった「情報の流れ」を、エントロピーというデータの乱雑さを測る指標と、ベイズネットワークというAI技術を使って分析しました。これにより、どの市場がリーダー役となって他の市場を動かしているのかが、目に見える形でわかるようになります。
