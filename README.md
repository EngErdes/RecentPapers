# 屋内環境における自動攻撃行動検知システム

**Original Title**: *Automatic Aggressive Behavior Detection System for Indoor Environment*

> **💡 一言要約**: AIが屋内の暴力的な動きを正確に見抜く

| 項目 | 内容 |
|---|---|
| **著者** | NS Samanu, MA Zulkifley, A Hussain |
| **掲載誌** | Lecture Notes on Research and Innovation in … |
| **アラートキーワード** | kalman filter |
| **原文リンク** | [https://books.google.com/books?hl=ja&lr=lang_ja|lang_en&id=fjRBEgAAQBAJ&oi=fnd&pg=PA93&dq="kalman+filter"&ots=1oRNmHxLux&sig=vWdwjp9G0-yeXZEJS26RC8XzklA](https://books.google.com/books?hl=ja&lr=lang_ja|lang_en&id=fjRBEgAAQBAJ&oi=fnd&pg=PA93&dq="kalman+filter"&ots=1oRNmHxLux&sig=vWdwjp9G0-yeXZEJS26RC8XzklA) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 生データのノイズ問題</b><br/>──────────────────────────────<br/>オプティカルフローの値をそのまま使うと予測精度が低くなる課題があった。"]
    S2["<b>【2. 本研究の着眼点】 確率モデルの導入</b><br/>──────────────────────────────<br/>動きのデータを統計的に処理するガウスモデリングの適用に着目した。"]
    S3["<b>【3. 技術的な新規性】 フィルタリングの最適化</b><br/>──────────────────────────────<br/>確率的な重み付けを行い、カルマンフィルターによる動的な追跡を改良。"]
    S4["<b>【4. 新規性による優位性】 攻撃行動の検知精度向上</b><br/>──────────────────────────────<br/>複雑な屋内環境でも、暴行などの異常な動きを安定して識別可能になった。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

屋内での暴力や攻撃的な行動を自動的に検知するために、光学的な動き（オプティカルフロー）を解析するシステムを提案しています。カルマンフィルターとガウスモデリングを組み合わせることで、ノイズの多い動きデータから高精度に異常を特定する手法を確立しました。

## ❓ どんな問題に取り組んだか

屋内監視において、暴行などの攻撃的行動をリアルタイムかつ正確に検知することは困難です。特に、カメラから得られる生の動きデータにはノイズが多く、従来のフィルタリング技術をそのまま適用しても予測精度が上がらないという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の核心は、オプティカルフローから得られるデータを直接扱うのではなく、ガウスモデリングを介して確率的なアプローチを取り入れた点にあります。この前処理を行うことで、カルマンフィルターによる状態推定が最適化され、複雑な動きの中から攻撃的なパターンを効果的に抽出できるようになりました。先行研究で課題だった動的データの不確実性を統計的に解消し、検知の安定性を大幅に向上させた点が主要な貢献です。

## 🎓 大学1年生向けの解説

建物の中で誰かが喧嘩をしたり暴れたりしたときに、AIがそれを自動で見つけ出す技術についての研究です。カメラは人の動きを「光の流れ」として捉えますが、そのままではデータがガタガタで、何が起きているか判断しにくいという問題があります。そこで、数学的なフィルター（カルマンフィルター）と統計的な手法を組み合わせて、データのノイズをきれいに取り除く工夫をしました。これにより、セキュリティカメラが「普通の動き」と「攻撃的な動き」を賢く区別できるようになります。
