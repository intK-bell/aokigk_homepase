# ホームページ2事業カード化 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** あおき業務企画のトップを、九州うまか手帖とBusiness Alchemistを選べる2カードのホーム画面にする。

**Architecture:** 既存の静的HTML構成を保ち、`index.html` のトップ画面だけをカード型に変更する。Business Alchemistの提供済みZIPは新しい空リポジトリへ内容を変えず登録し、Cloudflare上で得られる公開URLをホーム側リンクに設定する。

**Tech Stack:** HTML, CSS, vanilla JavaScript, GitHub contents

**Spec:** `docs/superpowers/specs/2026-12-20-modern-alchemist-home-design.md`

## Global Constraints

- 既存ホームページの作業は `design/modern-alchemist-home` ブランチに限定し、`main` を変更しない。
- DNS、ネームサーバー、Amplify、Cloudflareの本番設定を変更しない。
- トップには「九州うまか」と「Business Alchemist」のカードを2つ置く。
- 九州うまか手帖のリンク先は `https://kyushu-umaka.com/`。
- Business Alchemistカードは、実際に発行された公開URLが分かるまで最終リンクを確定しない。
- 自動テストは追加・実行しない。実装後の確認は既存ページ表示とリンクの手動確認に限定する。

## Review Focus

- Business Alchemist公開URLが未確定のまま本番リンクにならないこと — URLを受領した後にリンク先を目視確認する。
- 2カードが狭い画面で横にはみ出さないこと — スマートフォン幅でレイアウトを手動確認する。
- 既存の会社情報・プライバシーポリシー導線が残ること — トップおよび遷移先を手動確認する。
- キーボードフォーカスがカード上で分かること — Tab移動を手動確認する。
- 動きの低減設定に対応すること — prefers-reduced-motion設定で手動確認する。

---

### Task 1: ZIPのBusiness Alchemistサイトを新リポジトリへ登録

**Files:**
- Create in `intK-bell/Business-Alchemist`: `index.html`
- Create in `intK-bell/Business-Alchemist`: `alchemist-sticker.webp`
- Create in `intK-bell/Business-Alchemist`: `background-circuit.webp`
- Create in `intK-bell/Business-Alchemist`: `background-prototype.webp`
- Create in `intK-bell/Business-Alchemist`: `favicon.ico`
- Create in `intK-bell/Business-Alchemist`: `favicon.png`
- Create in `intK-bell/Business-Alchemist`: `hero.webp`
- Create in `intK-bell/Business-Alchemist`: `kensaku-aoki.webp`

- [ ] ZIP内の8ファイルを、内容を改稿せずリポジトリの `main` に登録する。
- [ ] GitHub上で8ファイルが存在することを確認する。
- [ ] KensakuがCloudflareダッシュボードでこのリポジトリを静的サイトとしてプレビュー公開し、発行されたURLを共有する。

### Task 2: 既存ホームページを2カード型に変更

**Files:**
- Modify: `intK-bell/aokigk_homepase/index.html`
- Preserve: `company.html`, `privacy-policy.html`, existing image assets

**Interfaces:**
- Consumes: 九州うまかURL `https://kyushu-umaka.com/` と、Task 1後に共有されるBusiness Alchemistの公開URL。
- Produces: 2つの事業リンクを持つ静的トップページ。

- [ ] `index.html` の折りたたみ式事業セレクターを、濃紺・墨色と琥珀色のアクセントを使った2カードレイアウトへ置き換える。
- [ ] 九州うまかカードを `https://kyushu-umaka.com/` に接続する。
- [ ] Business Alchemistカードを、共有された公開URLに接続する。
- [ ] デスクトップ2列、モバイル1列、明確なフォーカス表示と `prefers-reduced-motion` 対応を追加する。
- [ ] 会社情報・プライバシーポリシーへのリンクをフッターに残す。
- [ ] 変更を `design/modern-alchemist-home` ブランチに置き、作業差分を提示する。mainへはマージしない。

### Task 3: 手動確認

- [ ] `index.html`、会社情報、プライバシーポリシー、および2カードのリンクをブラウザで確認する。
- [ ] モバイル幅、Tabフォーカス、動きを抑える設定を手動確認する。
