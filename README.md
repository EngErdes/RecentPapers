# ASPを用いたリソース制約付きプロジェクトスケジューリング問題のモデリング

**Original Title**: *Modeling the Resource-Constrained Project Scheduling Problem with ASP*

> **💡 一言要約**: ASPの簡潔な記述で複雑なスケジューリングを最適化

| 項目 | 内容 |
|---|---|
| **著者** | MMS El-Kholany, M Gebser, Ð Markovic, G Zavan |
| **アラートキーワード** | rcpsp |
| **PDF** | [https://taasp.at/2026/assets/paper/30_Modeling_the_Resource_Constr.pdf](https://taasp.at/2026/assets/paper/30_Modeling_the_Resource_Constr.pdf) |
| **Git リポジトリ** | [https://github.com/prosysscience/RCPSP-ASPOCP2026](https://github.com/prosysscience/RCPSP-ASPOCP2026) |
| **原文リンク** | [https://taasp.at/2026/assets/paper/30_Modeling_the_Resource_Constr.pdf](https://taasp.at/2026/assets/paper/30_Modeling_the_Resource_Constr.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 定式化の複雑さ</b><br/>──────────────────────────────<br/>従来手法は数式が複雑で、新しい制約を追加する際の手間が非常に大きかった。"]
    S2["<b>【2. 本研究の着眼点】 ASPによる宣言的記述</b><br/>──────────────────────────────<br/>アルゴリズムを組むのではなく「何が正解か」というルールを記述するASPに着目。"]
    S3["<b>【3. 技術的な新規性】 簡潔なモデル構築</b><br/>──────────────────────────────<br/>RCPSPの構造を極限までシンプルに表現できるASPエンコーディングを開発。"]
    S4["<b>【4. 新規性による優位性】 柔軟性と実用性の両立</b><br/>──────────────────────────────<br/>中小規模の問題において、モデルの簡潔さが計算上の不利を補い、実用性を高めた。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

この論文では、限られた資源の中でタスクを最適に配置する「リソース制約付きプロジェクトスケジューリング問題（RCPSP）」を、回答セットプログラミング（ASP）を用いて解く手法を提案しています。中小規模の事例において、ASPの記述の簡潔さが従来手法の複雑さを上回る利点を持つことを実験によって示しました。

## ❓ どんな問題に取り組んだか

RCPSPは、限られたリソースを複数のタスクで共有しながら最短期間で完了させる難易度の高い最適化問題です。従来の数式ベースの手法では、制約の追加や変更が非常に複雑になり、モデルの構築と保守が困難であるという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、宣言型プログラミングの一種であるASPをRCPSPに適用し、極めてシンプルかつ直感的なエンコーディングを実現した点が画期的です。先行研究と比較して、モデルの可読性と拡張性を大幅に向上させつつ、実用的な規模の問題において十分な計算性能を発揮することを証明しました。これにより、複雑な制約条件を伴うスケジューリング問題へのASPの有効性を再定義しています。

## 🎓 大学1年生向けの解説

家を建てる計画を立てるとき、大工さんの人数や道具の数には限りがあります。このような「リソースの制限」を守りつつ、最も早く工事を終わらせるスケジュールを決めるのは、実はコンピュータにとっても非常に難しい問題です。この論文では、複雑な計算式を書く代わりに「守るべきルール」を教えるだけで答えを出してくれる『ASP』という魔法のような道具を使い、驚くほど短いプログラムでこの問題を解く方法を提案しました。
