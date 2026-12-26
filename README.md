# Avatar Protocol

Interoperability and service-exchange semantics for AI avatars.

**Status: planning / research charter only.** No implementation or validation is claimed.

## P0の結果（2026-12-26）

新しい通信規格は作らない。アバター同士はA2A、サービスの利用はMCPを使い、独自に決めるのは小さなデータ項目だけにする。

- [既存規格の比較](docs/research/STANDARDS_MAP.md)
- [足りない部分の洗い出し](docs/research/GAP_ANALYSIS.md)
- [ADR 0001: 新しい規格を作らない](docs/adr/0001-profiles-over-new-protocol.md)（提案）
- [連携プロファイル草案](docs/design/PROFILE_DRAFT.md)
- [脅威の整理](docs/design/THREAT_MODEL.md)

## 開発方針

P2 — 具体的な利用ケースから既存規格の不足を確認し、必要な場合のみ拡張する。

- [研究・開発指示書 / Research and development plan](IMPLEMENTATION_PLAN.md)
- [2040年の長期ビジョン](https://github.com/saketoshi/avatar-forge/blob/main/VISION_2040.md)
- [全体ロードマップ・リポジトリ責務](https://github.com/saketoshi/avatar-forge/blob/main/PORTFOLIO_ROADMAP.md)

実装担当は指示書に従って既存研究・OSSを調査し、採否の根拠をADRとして記録すること。技術選定・期間・予算は未確定。公開リポジトリには合成データのみを使用し、個人の会話・秘密情報を格納しない。

This project is part of the Agent-native Business research portfolio. Human-inspired behavior does not establish consciousness, legal personhood, or independent authorization.
