# IndoBERTを用いたTikTokコメントの観点別感情分析によるZ世代の従業員価値提案（EVP）の可視化

**Original Title**: *Mapping Employee Value Proposition among Generation Z through Aspect-Based Sentiment Analysis of TikTok Comments Using IndoBERT*

> **💡 一言要約**: TikTokの本音から探る、Z世代が求める理想の職場像

| 項目 | 内容 |
|---|---|
| **著者** | DE Lestari, AH Rahmatika, BOS Miranda, IFA Putri |
| **掲載誌** | Proceedings of the National … 2026 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://conferences.ittelkom-pwt.ac.id/index.php/centive/article/download/573/396](https://conferences.ittelkom-pwt.ac.id/index.php/centive/article/download/573/396) |
| **原文リンク** | [https://conferences.ittelkom-pwt.ac.id/index.php/centive/article/download/573/396](https://conferences.ittelkom-pwt.ac.id/index.php/centive/article/download/573/396) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 SNSデータの活用不足</b><br/>──────────────────────────────<br/>従来の調査ではZ世代の匿名性の高い本音や、リアルな不満を収集しきれない。"]
    S2["<b>【2. 本研究の着眼点】 TikTokへの着目</b><br/>──────────────────────────────<br/>若者が日常的に利用し、感情を吐露しやすいTikTokのコメントをデータソースとした。"]
    S3["<b>【3. 技術的な新規性】 IndoBERTとABSA</b><br/>──────────────────────────────<br/>インドネシア語特化型AIとSMOTEを用い、データの偏りを防ぎつつ詳細な分析を実施。"]
    S4["<b>【4. 新規性による優位性】 労働価値観の構造化</b><br/>──────────────────────────────<br/>Z世代がどの要素に満足・不満を感じるかを特定し、効果的な採用戦略の策定が可能に。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

Z世代が就職先に対して何を重視しているかを明らかにするため、TikTokのコメントをIndoBERTを用いて感情分析した研究です。特定の「観点」ごとにポジティブ・ネガティブを判定するABSA手法と、データ不均衡を解消するSMOTEを組み合わせ、高精度に労働価値観を特定しました。

## ❓ どんな問題に取り組んだか

従来のアンケート調査では、Z世代の匿名性の高い本音やリアルな感情を十分に捉えることが難しいという課題がありました。また、SNSのテキストデータは特定の感情に偏りやすく、機械学習モデルの精度が安定しない点も解決すべき問題でした。

## ✨ 何が新しい？何がすごい？（新規性）

インドネシア語に特化した言語モデル「IndoBERT」をTikTokの分析に適用し、給与や福利厚生といった観点（アスペクト）ごとの感情を抽出した点が革新的です。さらに、データの偏りを是正するSMOTEを学習データのみに適用する厳密な手法により、モデルの信頼性を高めています。これにより、Z世代の労働価値観をデータに基づき多角的に構造化することに成功しました。

## 🎓 大学1年生向けの解説

「会社が社員に提供する魅力」のことをEVPと呼びますが、今の若者（Z世代）が本当に何を求めているかを知るのは簡単ではありません。この研究では、Z世代がよく使うTikTokのコメント欄を最新のAIで分析しました。AIを使って「この会社は給料はいいけど、休みが少ない」といった具体的な本音を分類し、目に見える形に整理しています。これによって、企業はどうすれば若者に選んでもらえるかがわかるようになります。
