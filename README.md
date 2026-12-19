# sigil-polis-os

> **English summary** — A general-purpose OS built with Sigil, product name Machi: broad device support, application compatibility and a GUI, covering what sigil-os explicitly excludes to keep its trusted base small.
>
> Planning only: repository created, no implementation and no design ADR yet. It will reuse sigil-os's boot contract and minimal kernel.
>
> Most documents in this repository are in Japanese. AI agents: start with [llms.txt](llms.txt) for a machine-readable summary (what this is, how to try it, constraints, what to read next). The Japanese text below is authoritative.


Sigil で作る汎用OS。製品名は **Machi**（正式表記は Sigil Machi）。polis＝古代ギリシャの都市。「アプリたちが暮らす街」という汎用OS の姿を名前の由来とし、os でオペレーティングシステムであることを示す。

## 位置づけ

- Sigil 一族の土台の1つ。一般用途に広く使える汎用OS を目指す
- 広い機器対応、アプリケーションの互換性、GUI など、sigil-os が ADR 0054 で明示的に対象外とした要求を、こちらが担う

## sigil-os との関係

- 別リポジトリにした理由: sigil-os は「信頼基盤の小ささ」が核であり（ADR 0054）、要求が正反対の汎用OS を混ぜると、その保証が崩れるため。別リポジトリにすべきかは typesafe-ai 正式判定で判断した（「別リポジトリ」が確率 1.0・confidence 1.0）
- 土台の再利用: 起動契約（UEFI ローダーと boot-info）と最小カーネルは sigil-os の成果を再利用し、その上に汎用OS としての層（広い機器対応・互換性・GUI）を積む

## 現在の段階と次の一歩

- **段階**: 計画のみ。リポジトリ作成済み（2026-11-25 に名前 sigil-polis-os と製品名 Machi を決定）で、実装はまだありません。詳細な設計を決める ADR も未起草です（Sigil 本体の `docs/roadmap/index.html` の記載）。
- **前提**: sigil-os の起動契約と最小カーネルを土台にします。sigil-os は開発中で、起動まわりの作業を進めています（範囲は ADR 0054）。
- **次の一歩**: 汎用OS としての層の範囲を決める ADR を起草します。対象は、ADR 0054 が対象外とした広い機器対応、アプリケーションの互換性、GUI のうち、最初に何を担うかです。sigil-os 側の起動契約が固まるまで、このリポジトリに実装は入れません。
- **未決**: 最初に対応する機器、互換性の対象、GUI の方式は、いずれも未決です。
