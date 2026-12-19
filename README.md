# ID情報とマルチカメラ追跡を統合した店舗内人物トラッキングシステム

**Original Title**: *… the ID Portrait, With Minors Counted Under the ID Holder, a Card Pre-Authorization Hold, a Click-Wrap Terms Screen, In-Store Multi-Camera Tracking Linked to the …*

> **💡 一言要約**: 死角を越えて人物を繋ぐ、次世代の店舗内追跡技術

| 項目 | 内容 |
|---|---|
| **著者** | J Boll |
| **掲載誌** | 2026 |
| **アラートキーワード** | Multi Camera Tracking |
| **PDF** | [https://www.tdcommons.org/cgi/viewcontent.cgi?article=15342&context=dpubs_series](https://www.tdcommons.org/cgi/viewcontent.cgi?article=15342&context=dpubs_series) |
| **原文リンク** | [https://www.tdcommons.org/cgi/viewcontent.cgi?article=15342&context=dpubs_series](https://www.tdcommons.org/cgi/viewcontent.cgi?article=15342&context=dpubs_series) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 死角での追跡の中断</b><br/>──────────────────────────────<br/>カメラの視野が途切れると同一人物と認識できず、データが断片化してしまう。"]
    S2["<b>【2. 本研究の着眼点】 歩行予測と時間の統合</b><br/>──────────────────────────────<br/>最後に映った位置と時刻から、移動速度を予測して次の出現場所を論理的に推定する。"]
    S3["<b>【3. 技術的な新規性】 グローバルトラック生成</b><br/>──────────────────────────────<br/>各カメラの断片的な軌跡を、位置・時間・速度の整合性から1つの履歴に統合。"]
    S4["<b>【4. 新規性による優位性】 IDと行動の完全紐付け</b><br/>──────────────────────────────<br/>追跡データと決済・ID情報を結合し、入店から退店までの一貫した分析を実現。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

店舗内の複数カメラを跨いで人物を追跡し、ID情報や決済カードの事前承認と紐付ける技術を提案しています。タイムスタンプ、位置、予測歩行速度を利用することで、カメラの死角がある場所でも同一人物の動線を一本の「グローバルトラック」として統合します。

## ❓ どんな問題に取り組んだか

従来の監視システムでは、複数のカメラ間で人物を同一人物として認識し続けることが難しく、特にカメラの視野が重ならない場所で追跡が途切れる課題がありました。また、追跡データと実際の決済情報や個人IDを効率的に結びつける実用的な仕組みも不足していました。

## ✨ 何が新しい？何がすごい？（新規性）

この研究の核心は、タイムスタンプ、位置情報、そして「予測歩行速度」を組み合わせることで、カメラ同士の映像が重なっていないエリアでも人物の移動を論理的に繋ぎ合わせた点にあります。さらに、IDカードの所持情報やクレジットカードの事前承認、規約への同意といった実務的なプロセスを追跡システムに統合しています。これにより、単なる動線分析に留まらず、特定の個人に紐付いた一貫した購買行動の可視化を可能にしました。

## 🎓 大学1年生向けの解説

お店の中でたくさんのカメラがあっても、あなたがどこを歩いているかずっと追いかけ続ける技術の話です。たとえカメラに映らない「死角」を通っても、あなたの歩く速さから「次はここに出てくるはずだ」と予測して、別々のカメラの映像を一本の線に繋ぎます。さらに、お店の入り口で提示したIDやカードの情報と結びつけることで、誰が何に興味を持って、何を買おうとしているかを自動で正確に把握する仕組みを提案しています。
