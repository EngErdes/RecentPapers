# PhysMap: インタラクティブなシーンにおける物理パラメータのオンラインGaussian Splattingマッピング

**Original Title**: *PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes*

> **💡 一言要約**: 3D空間の「重さ」や「硬さ」を瞬時にマップ化

| 項目 | 内容 |
|---|---|
| **著者** | S Lee, S Ha, M Kang, K Kang, H Yu |
| **掲載誌** | arXiv preprint arXiv:2612.01495 2026 |
| **アラートキーワード** | gaussian process |
| **PDF** | [https://arxiv.org/pdf/2612.01495](https://arxiv.org/pdf/2612.01495) |
| **Git リポジトリ** | [https://github.com/Lab-of-AI-and-Robotics/PhysMap.1](https://github.com/Lab-of-AI-and-Robotics/PhysMap.1) |
| **原文リンク** | [https://arxiv.org/pdf/2612.01495](https://arxiv.org/pdf/2612.01495) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 形状と色の再現に限定</b><br/>──────────────────────────────<br/>従来は見た目の復元が主で、物体の重さや硬さを扱う仕組みが欠けていた。"]
    S2["<b>【2. 本研究の着眼点】 物理情報の効率的伝播</b><br/>──────────────────────────────<br/>似た見た目の物体は似た物理量を持つという性質を利用し推定を効率化する。"]
    S3["<b>【3. 技術的な新規性】 ガウス過程による推論</b><br/>──────────────────────────────<br/>GPを用いて未計測の物体の物理量を予測し、次に測るべき物体を自動選定。"]
    S4["<b>【4. 新規性による優位性】 最小限の計測で高精度</b><br/>──────────────────────────────<br/>数個の物体を測るだけでシーン全体の密度や剛性を高い精度で特定できる。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

3Dシーン内の物体の密度や剛性といった物理特性を、Gaussian Splattingを用いてリアルタイムで推定・マッピングする手法を提案しました。ガウス過程を活用することで、少数の物体を計測するだけでシーン全体の物理属性を効率的に伝播・予測することが可能です。

## ❓ どんな問題に取り組んだか

従来の3D表現技術は形状や色の復元には優れていますが、物体の密度や剛性などの物理パラメータを効率的に取得する手法が不足していました。特に、大規模なシーンで全ての物体の物理特性を個別に計測することは、時間とコストの面で非常に困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

Gaussian Splattingに物理属性を統合し、オンラインで更新可能な地図（PhysMap）を構築した点が最大の特徴です。ガウス過程（GP）を導入し、見た目が似た物体へ物理特性を自動で伝播させるとともに、次に計測すべき最適な物体を選択するアクティブラーニング的な仕組みを実現しました。これにより、わずか数個のサンプリングでシーン全体の推定誤差を大幅に低減できます。

## 🎓 大学1年生向けの解説

この研究は、ロボットが新しい部屋に入ったときに「どの物が重くて、どれが柔らかいか」を素早く理解するための技術です。3Dスキャンで見た目を作るのと同時に、少し触ってみるだけで、似た形の他の物体の重さも予想できるようにしました。全部を調べなくても、数学的な予測（ガウス過程）を使って賢くサボりながら、正確な「物理的な地図」を作り上げます。
