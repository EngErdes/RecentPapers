# NLPによる特徴抽出とハイブリッドSMOTE+GAN過学習を用いた内部脅威検知の向上

**Original Title**: *Enhancing Insider Threat Detection Using NLP-Driven Feature Extraction and Hybrid SMOTE+ GAN-Based Oversampling*

> **💡 一言要約**: NLPと生成AIで巧妙な内部不正を見破る

| 項目 | 内容 |
|---|---|
| **著者** | K Kundiya, Y Haribhakta |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://www.researchgate.net/profile/Ketan-Kundiya/publication/419240991_Enhancing_Insider_Threat_Detection_Using_NLP-Driven_Feature_Extraction_and_Hybrid_SMOTEGAN-Based_Oversampling/links/6b1ed20b523ea604dd979f89/Enhancing-Insider-Threat-Detection-Using-NLP-Driven-Feature-Extraction-and-Hybrid-SMOTE-GAN-Based-Oversampling.pdf](https://www.researchgate.net/profile/Ketan-Kundiya/publication/419240991_Enhancing_Insider_Threat_Detection_Using_NLP-Driven_Feature_Extraction_and_Hybrid_SMOTEGAN-Based_Oversampling/links/6b1ed20b523ea604dd979f89/Enhancing-Insider-Threat-Detection-Using-NLP-Driven-Feature-Extraction-and-Hybrid-SMOTE-GAN-Based-Oversampling.pdf) |
| **原文リンク** | [https://www.researchgate.net/profile/Ketan-Kundiya/publication/419240991_Enhancing_Insider_Threat_Detection_Using_NLP-Driven_Feature_Extraction_and_Hybrid_SMOTEGAN-Based_Oversampling/links/6b1ed20b523ea604dd979f89/Enhancing-Insider-Threat-Detection-Using-NLP-Driven-Feature-Extraction-and-Hybrid-SMOTE-GAN-Based-Oversampling.pdf](https://www.researchgate.net/profile/Ketan-Kundiya/publication/419240991_Enhancing_Insider_Threat_Detection_Using_NLP-Driven_Feature_Extraction_and_Hybrid_SMOTEGAN-Based_Oversampling/links/6b1ed20b523ea604dd979f89/Enhancing-Insider-Threat-Detection-Using-NLP-Driven-Feature-Extraction-and-Hybrid-SMOTE-GAN-Based-Oversampling.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データ不足と類似性</b><br/>──────────────────────────────<br/>不正例が極端に少なく、正常な行動との区別が曖昧なため検知が困難。"]
    S2["<b>【2. 本研究の着眼点】 NLPと生成AIの融合</b><br/>──────────────────────────────<br/>行動を言語として捉え、生成AIで不足する不正データを補完する発想。"]
    S3["<b>【3. 技術的な新規性】 SMOTE+GAN手法</b><br/>──────────────────────────────<br/>SMOTEとGANを組み合わせ、より高品質で多様な擬似不正データを生成。"]
    S4["<b>【4. 新規性による優位性】 検知精度の劇的向上</b><br/>──────────────────────────────<br/>データの偏りを解消したことで、巧妙な内部脅威を高精度に識別可能。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

正当な業務行動に紛れ込む内部脅威を検知するため、NLPによる特徴抽出とSMOTEおよびGANを組み合わせたデータ増幅手法を提案しています。不均衡なデータセットの問題を解決し、高度な検知精度を実現しました。

## ❓ どんな問題に取り組んだか

内部脅威は正当な従業員の行動と酷似しており、従来の監視手法では区別が非常に困難です。また、実際の不正データは極めて希少であるため、機械学習モデルの学習において深刻なデータ不均衡が生じています。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、NLPによる高度な行動解析と、SMOTEとGANを融合させた独自のデータ増幅（オーバーサンプリング）手法を組み合わせた点にあります。単なるデータ複製ではなく、GANによってリアルで多様な不正パターンを生成することで、モデルの汎化性能を飛躍的に高めました。これにより、異種混合なデータソースからでも精度の高い検知が可能になっています。

## 🎓 大学1年生向けの解説

会社の内部の人が情報を盗むなどの「内部不正」は、普通の仕事のふりをして行われるため、見つけるのがとても大変です。この研究では、AIを使って社員の行動記録を「言葉」のように解析し、さらに少ない不正の例をAIで本物そっくりに増やして学習させました。これにより、今まで見逃されていたような巧妙な不正も、AIがしっかり見つけられるようになりました。
