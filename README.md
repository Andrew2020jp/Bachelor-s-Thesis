# Bachelor-s-Thesis
# 劣化アトミックブロードキャストを用いた分散台帳アルゴリズム

## Distributed Ledger Algorithm under Degraded Atomic Broadcast

Bachelor’s Thesis / 学部卒業論文
Andrew Wong Wey Chee / アンドリュー・ウンウェーチー
Fukui University of Technology / 福井工業大学 (2025) 

---

## 概要 / Overview

### 日本語

本研究では、アトミックブロードキャスト（Atomic Broadcast）の均一全順序性（Uniform Total Order）が劣化した環境下においても、結果整合性（Eventual Consistency）を維持できる分散台帳アルゴリズムを提案した。特に、Eclipse攻撃のようなネットワーク攻撃によって、一部の被害サーバが誤った順序でメッセージを受信する状況を想定している。 

提案手法では、ペアワイズ多数決、有向グラフ構築、トポロジカルソートを用いて、正しいメッセージ順序を復元する。これにより、劣化した通信環境下でも分散台帳の最終的な整合性を保証する。 

### English

This research proposes a distributed ledger algorithm that preserves eventual consistency even when the Uniform Total Order property of Atomic Broadcast is degraded. The study assumes network attacks such as Eclipse attacks, where victim servers may receive messages in incorrect orders. 

The proposed method reconstructs the correct message sequence using pairwise majority voting, directed graph construction, and topological sorting. As a result, the distributed ledger can maintain consistency even under degraded communication environments. 

---

## 主な貢献 / Key Contributions

### 日本語

* 劣化した均一全順序性モデルを提案
* 分散台帳向けクライアント・サーバアルゴリズムを設計
* 補題と定理による形式的証明を実施
* 多数決ベースで正しい順序を復元する方式を提案

### English

* Introduced a degraded Uniform Total Order model
* Designed client/server algorithms for distributed ledgers
* Provided formal correctness proofs using lemmas and theorems
* Proposed a majority-voting-based sequence reconstruction method

---

## 使用技術・概念 / Technologies & Concepts

* Distributed Systems / 分散システム
* Distributed Ledger Technology (DLT) / 分散台帳技術
* Atomic Broadcast
* Eventual Consistency / 結果整合性
* Topological Sorting / トポロジカルソート
* Fault Tolerance / 耐障害性
* Network Attack Models / ネットワーク攻撃モデル

---

## 論文構成 / Thesis Structure

1. Introduction / はじめに
2. Preliminaries / 準備
3. Algorithms and Correctness Proofs / アルゴリズムと正当性証明
4. Conclusion and Future Work / まとめと今後の課題 

---

## Reference / 参考文献

Andrew Wong Wey Chee,
“Distributed Ledger Algorithm under Degraded Atomic Broadcast”
Bachelor’s Thesis, Fukui University of Technology, 2025.
