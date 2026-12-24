# ZigBeeプロトコルにおけるRSSI平滑化のためのカルマンフィルタの実装

**Original Title**: *Implementation of Kalman Filter for Smoothing RSSI in ZigBee Protocol*

> **💡 一言要約**: カルマンフィルタでZigBeeの通信ノイズを劇的に改善

| 項目 | 内容 |
|---|---|
| **著者** | MHR Ismar, MUH Al Rasyid, S Sukaridhoto |
| **掲載誌** | Lecture Notes on Advanced Research in … |
| **アラートキーワード** | kalman filter |
| **原文リンク** | [https://books.google.com/books?hl=ja&lr=lang_ja|lang_en&id=fDRBEgAAQBAJ&oi=fnd&pg=PA196&dq="kalman+filter"&ots=3A3RNvci33&sig=dhcifWt5W_1Tf7qSWZCQVWwFeMY](https://books.google.com/books?hl=ja&lr=lang_ja|lang_en&id=fDRBEgAAQBAJ&oi=fnd&pg=PA196&dq="kalman+filter"&ots=3A3RNvci33&sig=dhcifWt5W_1Tf7qSWZCQVWwFeMY) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 RSSIの激しい変動と環境ノイズ</b><br/>──────────────────────────────<br/>通信環境によってRSSIが激しく変動し、正確なデータ取得が困難な点。"]
    S2["<b>【2. 本研究の着眼点】 状態推定アルゴリズムの適用</b><br/>──────────────────────────────<br/>予測と観測を繰り返すカルマンフィルタにより、ノイズを除去する着眼点。"]
    S3["<b>【3. 技術的な新規性】 カルマンフィルタの実装最適化</b><br/>──────────────────────────────<br/>ZigBeeプロトコル上で動くようにフィルタを設計し、RSSI値を高速に平滑化。"]
    S4["<b>【4. 新規性による優位性】 極めて高いRSSIの安定性</b><br/>──────────────────────────────<br/>変動幅を1dBm以内に抑え、精密な位置推定や距離測定への道を拓いた。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

ZigBee通信において受信信号強度（RSSI）に含まれるノイズを低減するため、カルマンフィルタを適用した研究です。実験の結果、カルマンフィルタを用いることで、障害物がない環境でのRSSI値を-55 dBmから-56 dBmの範囲で安定させることに成功しました。

## ❓ どんな問題に取り組んだか

無線通信プロトコルであるZigBeeでは、周囲の環境ノイズによって受信信号強度（RSSI）が激しく変動するという課題がありました。この不安定さは、正確な距離測定や信頼性の高い位置推定を行う上での大きな障害となっていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、予測と修正を繰り返す状態推定器であるカルマンフィルタをZigBeeデバイスに最適化して実装しました。先行研究に比べ、ソフトウェア制御のみでRSSIの変動幅を極めて小さく抑え、特定の条件下で高い安定性を実現した点が主要な貢献です。これにより、追加のハードウェアなしで高精度な信号処理を可能にしました。

## 🎓 大学1年生向けの解説

無線通信では、電波の強さがノイズのせいで常にフラフラと変化してしまいます。この研究では「カルマンフィルタ」という賢い数学的処理を使って、そのフラフラをきれいに取り除く方法を提案しました。これを使うと、電波の強さがピタッと一定になるため、デバイスがどこにあるかをより正確に突き止めることができます。プログラムの工夫だけで通信の質を向上させた点が非常に優れています。
