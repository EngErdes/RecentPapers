# すべてのカットをゼロショットで：トーキー時代のハリウッド映画と名作映画におけるフレーミングと持続時間の分離

**Original Title**: *Every Shot, Zero-Shot: The Decoupling of Framing and Duration in Sound-Era Hollywood and Prestige Film*

> **💡 一言要約**: 映画の構図と時間の100年史をAIで解明

| 項目 | 内容 |
|---|---|
| **著者** | T Arnold, L Tilton |
| **掲載誌** | Computational Humanities Research 2027 |
| **アラートキーワード** | zero shot |
| **PDF** | [https://anthology.ach.org/volumes/vol0007/every-shot-zero-shot-the-decoupling-of-framing-and-duration/10.63744@1qSdmDiMkqLW.pdf](https://anthology.ach.org/volumes/vol0007/every-shot-zero-shot-the-decoupling-of-framing-and-duration/10.63744@1qSdmDiMkqLW.pdf) |
| **Git リポジトリ** | [https://github.com/taylor-arnold/replication](https://github.com/taylor-arnold/replication) |
| **原文リンク** | [https://anthology.ach.org/volumes/vol0007/every-shot-zero-shot-the-decoupling-of-framing-and-duration/10.63744@1qSdmDiMkqLW.pdf](https://anthology.ach.org/volumes/vol0007/every-shot-zero-shot-the-decoupling-of-framing-and-duration/10.63744@1qSdmDiMkqLW.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 大規模分析の限界</b><br/>──────────────────────────────<br/>手作業による分析ではサンプル数が限られ、映画史の全体像を把握できなかった。"]
    S2["<b>【2. 本研究の着眼点】 AIによる自動解析</b><br/>──────────────────────────────<br/>1,300本以上の映画全編に対し、ショットの長さと構図を自動抽出する手法を採用。"]
    S3["<b>【3. 技術的な新規性】 ゼロショット学習の応用</b><br/>──────────────────────────────<br/>事前学習なしで多様な構図を認識できる技術を使い、膨大なショットを高精度に分類。"]
    S4["<b>【4. 新規性による優位性】 演出の進化を可視化</b><br/>──────────────────────────────<br/>構図と時間の相関が弱まる「分離」を突き止め、映画表現の自由化を歴史的に証明。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

1,300本以上の長編映画を対象に、全ショットの持続時間とフレーミング（構図）をAIで自動測定し、映画史における演出の変化を定量的に分析しました。かつては構図とカットの長さには強い相関がありましたが、時代とともにそれらが互いに独立した要素として扱われるようになった「デカップリング」の過程を明らかにしています。

## ❓ どんな問題に取り組んだか

映画史の研究において、ショットの長さと構図は重要な視覚要素ですが、これまでは研究者が手作業で分析していたため、数千本の映画を網羅するような大規模なデータ分析は困難でした。特に、特定の構図がどの程度の時間維持されるべきかという演出上の慣習が、歴史的にどのように変化してきたかは客観的に示されていませんでした。

## ✨ 何が新しい？何がすごい？（新規性）

1,300本を超える膨大な映画作品の全ショットを、ゼロショット学習モデルを用いて解析し、持続時間とフレーミングの関係を大規模に定量化した点が画期的です。単なる統計にとどまらず、時間の経過とともに「フレーミングの種類」が「カットの長さ」の制約から切り離され、演出の自由度が増していく現象を「デカップリング」として初めて特定しました。これにより、ハリウッド映画の文法がより複雑で動的なリズムへと進化したことを実証した点が、先行研究に対する大きな貢献です。

## 🎓 大学1年生向けの解説

映画を観ているとき、カメラがアップになったり遠くから映したりする「構図」と、次の場面に切り替わるまでの「時間」には、実は密接な関係があります。この研究では、100年分・1,300本以上の映画をAIを使って分析し、その関係が時代とともにどう変わったかを調べました。昔の映画は「この構図ならこのくらいの長さ」という決まりが強かったのですが、現代に近づくほどそのルールが自由になり、より多彩な表現が生まれていることがデータで証明されました。映画という芸術の進化を、最新のコンピュータ技術で解き明かした研究です。
