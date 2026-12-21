# Love and Deepspaceのレビュー感情分析：SVM、LightGBM、XGBoost、SMOTE、SHAPを用いた解析

**Original Title**: *Analisis Sentimen Ulasan Love and Deepspace Menggunakan SVM, LightGBM, XGBoost, SMOTE, dan SHAP*

> **💡 一言要約**: 乙女ゲームの声をAIで解読し、改善の鍵を可視化

| 項目 | 内容 |
|---|---|
| **著者** | SA Rahmah |
| **掲載誌** | Indonesian Journal of Innovation Multidisipliner … 2026 |
| **アラートキーワード** | SMOTE |
| **原文リンク** | [https://repository.aks.or.id/id/eprint/5278/](https://repository.aks.or.id/id/eprint/5278/) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データ不均衡による誤判定</b><br/>──────────────────────────────<br/>ポジティブな意見が多すぎて、重要な不満点などの少数意見をAIが無視してしまう課題。"]
    S2["<b>【2. 本研究の着眼点】 少数派データを補う手法</b><br/>──────────────────────────────<br/>SMOTE技術で少数データを人工的に増やし、偏りのない学習環境を整えたこと。"]
    S3["<b>【3. 技術的な新規性】 複数モデルとSHAPの融合</b><br/>──────────────────────────────<br/>高性能な3つのAIを比較し、さらにSHAPで判断根拠を可視化する仕組みを構築。"]
    S4["<b>【4. 新規性による優位性】 改善に直結する分析精度</b><br/>──────────────────────────────<br/>高精度な分類に加え、どの単語が不満に繋がったかを特定でき、開発の改善に直結する。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

人気乙女ゲーム「Love and Deepspace」のユーザーレビューを対象に、機械学習を用いた感情分析を行う研究です。データの偏りを解消するSMOTEと、AIの判断を可視化するSHAPを組み合わせることで、精度の高い分類と改善に向けた根拠の提示を両立しています。

## ❓ どんな問題に取り組んだか

アプリストアのレビューはポジティブな意見に偏る傾向があり、通常のAIモデルでは少数派の重要な不満意見を正確に判別できない課題があります。また、AIがなぜそのように判定したのかというプロセスがブラックボックス化しているため、開発者が具体的な対策を立てにくいという問題もありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、最新の人気タイトル「Love and Deepspace」を対象とし、不均衡データの解決策としてSMOTEを導入することで、少数派の意見も高い精度で捉えられるようにしました。SVMやXGBoostなどの複数のモデルを比較検証し、最適な分類アルゴリズムを特定しています。さらに、SHAPを組み合わせて感情判定に寄与した単語を特定可能にしたことで、単なる分類に留まらず、具体的なゲーム改善に直結する洞察を提供できる点が大きな貢献です。

## 🎓 大学1年生向けの解説

スマホゲームの感想には「大好き」という褒め言葉もあれば、「ここがダメ」という厳しい意見もありますが、感想の数に偏りがあるとAIは正しく学習できません。この研究では、足りないデータを人工的に補う魔法のような技術（SMOTE）を使い、最新のAIたちにゲームのレビューを正しく読み取らせました。さらに、AIが「どの言葉を重視して判断したか」を図で見えるようにしたので、ゲームを作る人がユーザーの本音をより深く理解できるようになっています。
