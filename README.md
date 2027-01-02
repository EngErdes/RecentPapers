# カルマンフィルタを用いた動力用電池のパラメータ同定と状態推定

**Original Title**: *Kalman filter–based parameter identification and state estimation of power batteries*

> **💡 一言要約**: 電池の残量をカルマンフィルタで高精度に追跡

| 項目 | 内容 |
|---|---|
| **著者** | Z Li, W Xiang |
| **掲載誌** | Diagnostyka 2026 |
| **アラートキーワード** | kalman filter |
| **PDF** | [http://www.diagnostyka.net.pl/pdf-247407-153935?filename=Kalman-filter-based-param.pdf](http://www.diagnostyka.net.pl/pdf-247407-153935?filename=Kalman-filter-based-param.pdf) |
| **原文リンク** | [http://www.diagnostyka.net.pl/pdf-247407-153935?filename=Kalman-filter-based-param.pdf](http://www.diagnostyka.net.pl/pdf-247407-153935?filename=Kalman-filter-based-param.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 固定パラメータの限界</b><br/>──────────────────────────────<br/>電池の劣化や環境変化を考慮できず、推定精度が時間とともに低下する課題があった。"]
    S2["<b>【2. 本研究の着眼点】 オンラインでの逐次更新</b><br/>──────────────────────────────<br/>走行中も電池内部の特性数値をリアルタイムで修正し続ける仕組みの導入に着目。"]
    S3["<b>【3. 技術的な新規性】 カルマンフィルタの活用</b><br/>──────────────────────────────<br/>非線形な電池の挙動を数式化し、観測データから最適な値を導き出す計算手法を構築。"]
    S4["<b>【4. 新規性による優位性】 状況に左右されない精度</b><br/>──────────────────────────────<br/>どんな使用状況でもバッテリーの状態を正確に把握でき、安全で効率的な運用が可能に。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

等価回路モデルを用いた電池の充電状態（SOC）と内部パラメータを同時に推定する手法を提案しています。カルマンフィルタを活用することで、電池の複雑な非線形特性をリアルタイムで捉え、高精度な監視を実現しました。

## ❓ どんな問題に取り組んだか

電池の内部状態は直接計測できないため、充放電に伴う特性変化を正確に把握することが困難でした。特に劣化や温度変化の影響により、従来の固定パラメータを用いた推定手法では誤差が大きくなるという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

等価回路モデルの状態空間表現にカルマンフィルタを適用し、SOC推定とパラメータ同定をオンラインで同時に実行する点が独創的です。先行研究ではパラメータを固定することが一般的でしたが、本研究では動的な特性変化を逐次更新する仕組みを構築しました。これにより、非線形なダイナミクスを持つ電池に対しても、環境変化に左右されない極めて高い推定精度とロバスト性を両立させています。

## 🎓 大学1年生向けの解説

スマホや電気自動車のバッテリーにある「残量表示」をより正確にするための研究です。電池は使い続けると性能が変わるため、単純な計算ではズレが生じてしまいます。この論文では、数学的な予測テクニックを使って、刻々と変わる電池の状態をリアルタイムで計算し直す仕組みを作りました。これによって、電池をより長く、安全に使い切ることが可能になります。
