# 3自由度ヘリコプターモデルにおけるファジィ適応カルマンフィルタを用いた異常検知

**Original Title**: *Anomaly Detection with Fuzzy Adaptive Kalman Filter on 3DoF Helicopter Model*

> **💡 一言要約**: ファジィ制御で進化する高度な異常検知

| 項目 | 内容 |
|---|---|
| **著者** | AC Arican, EH Copur, F Candan |
| **掲載誌** | 2026 |
| **アラートキーワード** | kalman filter  "anomaly ... |
| **PDF** | [https://skoge.folk.ntnu.no/prost/proceedings/ifac2026_IFACWC26_preprints/files/2522.pdf](https://skoge.folk.ntnu.no/prost/proceedings/ifac2026_IFACWC26_preprints/files/2522.pdf) |
| **原文リンク** | [https://skoge.folk.ntnu.no/prost/proceedings/ifac2026_IFACWC26_preprints/files/2522.pdf](https://skoge.folk.ntnu.no/prost/proceedings/ifac2026_IFACWC26_preprints/files/2522.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 固定的な設定による適応不足</b><br/>──────────────────────────────<br/>ノイズ特性の変化に対応できず、異常検知の精度が環境に左右される。"]
    S2["<b>【2. 本研究の着眼点】 ファジィ論理による柔軟な補正</b><br/>──────────────────────────────<br/>誤差の大きさに合わせて、計算の重み付けを動的に変更する発想を採用。"]
    S3["<b>【3. 技術的な新規性】 適応型FAKFアルゴリズム</b><br/>──────────────────────────────<br/>観測残差に基づきフィルタの利得をリアルタイム最適化する仕組みを構築。"]
    S4["<b>【4. 新規性による優位性】 不確実な環境での高精度検知</b><br/>──────────────────────────────<br/>3自由度モデル特有の複雑な挙動でも、高い信頼性と効率を両立した。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

複雑な動きをする3自由度ヘリコプターモデルを対象に、ファジィ論理を組み込んだ新しい適応型カルマンフィルタ（FAKF）による異常検知手法を提案しています。従来のフィルタが苦手としていた動的な環境変化やノイズの不確実性を、計算効率を維持したまま克服することに成功しました。

## ❓ どんな問題に取り組んだか

従来のカルマンフィルタは事前にノイズ特性などのパラメータを厳密に設定する必要があり、実際の運用環境で生じる予期せぬ変化や誤差に弱いという課題がありました。特にヘリコプターのような複雑なシステムでは、この設定のズレが異常検知の精度を著しく低下させていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の最大の貢献は、カルマンフィルタにファジィ推論を統合し、観測データに基づいてフィルタの挙動をリアルタイムで自己調整する「ファジィ適応メカニズム」を開発した点です。先行研究の多くが固定的なパラメータに依存していたのに対し、本手法は状況に応じて柔軟に補正を行うため、未知のノイズ環境下でも高い推定精度を維持できます。これにより、3自由度モデル特有の非線形な挙動の中でも、極めて高い信頼性で異常を特定できるようになりました。

## 🎓 大学1年生向けの解説

ヘリコプターが故障したり変な動きをしたりするのを、AIのような計算機を使って素早く見つけるための研究です。従来の方法は「計算は得意だけど柔軟性がない」という弱点がありましたが、そこに「だいたいこれくらい」という人間の直感に近い判断（ファジィ論理）を組み合わせました。これによって、風などの邪魔なノイズがあっても、ヘリコプターの本当の異常だけを賢く見つけ出せるようになります。
