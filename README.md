# UniResAvatar: 品質と計算コストを調整可能な1枚の画像から作るアニメーション対応3Dアバター

**Original Title**: *UniResAvatar: Multi-Level One-shot Animatable Gaussian Avatars with Adjustable Quality--Cost Trade-offs*

> **💡 一言要約**: 写真1枚で高品質な3Dアバターを自由自在に生成

| 項目 | 内容 |
|---|---|
| **著者** | Z Zhang, W Zhang, W Lei, R Liu, X Zhang |
| **アラートキーワード** | one shot |
| **PDF** | [https://assets-eu.researchsquare.com/files/rs-11744592/v1_covered_40ba6f90-3740-4af6-9f7d-cb6d96280693.pdf?c=1795767610](https://assets-eu.researchsquare.com/files/rs-11744592/v1_covered_40ba6f90-3740-4af6-9f7d-cb6d96280693.pdf?c=1795767610) |
| **原文リンク** | [https://assets-eu.researchsquare.com/files/rs-11744592/v1_covered.pdf](https://assets-eu.researchsquare.com/files/rs-11744592/v1_covered.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 計算コストの増大</b><br/>──────────────────────────────<br/>高品質化に伴う処理速度の低下と柔軟なリソース調整の欠如が課題"]
    S2["<b>【2. 本研究の着眼点】 階層的テンプレート</b><br/>──────────────────────────────<br/>密度が異なる複数のテンプレートを1つのフレームワークに統合"]
    S3["<b>【3. 技術的な新規性】 解像度の動的制御</b><br/>──────────────────────────────<br/>FLAMEメッシュの細分化により多段階の3Dガウス配置を最適化"]
    S4["<b>【4. 新規性による優位性】 柔軟な運用性能</b><br/>──────────────────────────────<br/>単一モデルでデバイスに応じた品質と速度の自在な調整が可能に"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

たった1枚の顔写真から、表情を自由に動かせる3Dアバターを生成するフレームワーク「UniResAvatar」を提案しました。3Dガウシアン・スプラッティングを活用し、用途に合わせて品質と動作速度のバランスを柔軟に調整できるのが特徴です。

## ❓ どんな問題に取り組んだか

従来の1枚の画像から作るアバター生成技術では、高品質な見た目を目指すと計算時間がかかりすぎ、逆に速度を重視すると細かな表情が崩れるという問題がありました。また、1つのモデルで異なる計算リソースに対応させることも困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

FLAMEメッシュテンプレートを基準に、細分化と粗視化を組み合わせたマルチレベルの階層構造を構築した点が画期的です。これにより、単一の訓練済みモデルでありながら、必要に応じて描画密度を変更し、品質とコストのトレードオフを動的に制御することを可能にしました。先行研究と比較しても、ワンショット（画像1枚）での再構成精度と、アニメーションの自然さにおいて高い性能を示しています。

## 🎓 大学1年生向けの解説

自分の顔写真1枚から、自分そっくりで笑ったり喋ったりできる3Dキャラクターを作る技術です。この技術のすごいところは、使う機器の性能に合わせて、画質を最高にするか、動きの滑らかさを優先するかを自由に変えられる点です。まるでゲームの画質設定のように、アバターの精細さを調整できるため、スマホから高性能PCまで幅広く活用できます。1枚の写真から、見えていない横顔なども予測して綺麗に作り出します。
