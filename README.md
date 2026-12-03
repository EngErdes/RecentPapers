# ブロイラー鶏舎における環境予測と異常検知のための説明可能なIoT-AIフレームワーク

**Original Title**: *An Explainable IoT-AI Framework for Environmental Forecasting and Anomaly Detection in Broiler Chicken Housing*

> **💡 一言要約**: AIとIoTで鶏の健康を守る、根拠の見える異常検知

| 項目 | 内容 |
|---|---|
| **著者** | DN Adli, TN Fatyanosa, F Al-Huda, JA Inggrida… |
| **掲載誌** | Results in Engineering 2026 |
| **アラートキーワード** | anomaly detection |
| **原文リンク** | [https://www.sciencedirect.com/science/article/pii/S2590123026053570](https://www.sciencedirect.com/science/article/pii/S2590123026053570) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 判断理由が不明なAI</b><br/>──────────────────────────────<br/>AIが異常を検知しても、その理由が不明で現場の対応が遅れる"]
    S2["<b>【2. 本研究の着眼点】 説明可能性の統合</b><br/>──────────────────────────────<br/>予測技術と説明可能なAIを組み合わせ、判断の根拠を可視化する"]
    S3["<b>【3. 技術的な新規性】 予測残差による検知</b><br/>──────────────────────────────<br/>AIの予測と実測の差を分析し、教師なしで異常を自動的に特定"]
    S4["<b>【4. 新規性による優位性】 納得感のある監視</b><br/>──────────────────────────────<br/>高い検知精度と根拠の提示により、迅速かつ正確な鶏舎管理を実現"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

IoTセンサーと深層学習を組み合わせ、鶏舎内の温度や湿度などの環境をリアルタイムで予測・監視するシステムを提案した研究です。AIがなぜその異常を検知したのかを示す「説明可能性（XAI）」を備えており、養鶏現場での迅速な意思決定を支援します。

## ❓ どんな問題に取り組んだか

大規模な養鶏場では微細な環境変化が鶏の健康に深刻な影響を与えますが、従来の監視方法では異常の早期発見が困難でした。また、既存のAIモデルは判断の根拠が不明確な「ブラックボックス」であり、現場の管理者がAIの警告を信頼して対策を講じにくいという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、環境予測と「教師なし学習」による異常検知を統合し、さらに説明可能なAI（XAI）を組み込んだ点にあります。先行研究と異なり、予測値と実際の計測値のズレ（残差）を解析することで、ラベル付けされていない未知の異常を1〜2%の精度で特定することに成功しました。また、AIの判断根拠を可視化することで、技術者以外でも異常の原因を特定できる実用的なワークフローを提供しています。

## 🎓 大学1年生向けの解説

ニワトリが育つ鶏舎の温度や湿度は、健康管理にとって非常に重要です。この研究では、センサーを使って未来の環境を予測し、いつもと違う動きがあればすぐにAIが教えてくれる仕組みを作りました。一番のポイントは、AIが「なぜ異常だと思ったか」という理由も一緒に教えてくれるため、人間が自信を持ってニワトリを助けに行けるようになることです。
