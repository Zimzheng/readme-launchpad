<div align="center">

# README Launchpad

</div>

<p align="center"><strong>GitHub README の作成・改訂・レビューを支援する Agent Skill</strong></p>

<p align="center">リポジトリを確認し、内容やデモ、導入手順を整え、多言語版も管理できます。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#インストールと使い方">インストールと使い方</a> · <a href="#例--readme-を新規作成">作成例</a> · <a href="SKILL.md">スキルの手順</a></p>

<p align="center">
  <a href="#例--readme-を新規作成">
    <img src="assets/readme-preview.ja.png" alt="日本語の作成例。README の初稿を依頼する文と、得られる成果を示しています。" width="840">
  </a>
</p>

## 利用シーン

- **新規作成** · コード、設定、動作例をもとに、新しいプロジェクトや文書のないリポジトリの README を作成します。
- **既存の文書を改訂** · ページ全体の構成変更、デモの追加、特定の節の修正に対応し、関連するコマンド、リンク、翻訳も更新します。
- **レビューと提案** · 説明の正確さ、導入手順、表示の問題に優先順位を付け、根拠と修正案を示します。
- **公開前の確認** · 公開するリンクや素材を点検し、機密情報や引用元を確認します。

## インストールと使い方

README Launchpad は [Agent Skill](https://agentskills.io/specification) です。スキルのディレクトリ一式を利用中のアシスタントが読み込む場所に置き、その環境の方法で呼び出します。作成・改訂・レビューではリポジトリ内の資料を確認します。ファイル変更、コマンド実行、公開の可否は、ホストの機能とタスクに付与された権限によって決まります。

### インストール例 · Codex

Git を用意し、macOS、Linux などの互換シェルで実行します。クローン先は [Codex のユーザースキル用ディレクトリ](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) です。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

すでに Git でクローン済みの場合は、そのディレクトリで `git pull --ff-only` を実行してください。

### 例 · README を新規作成

```text
readme-launchpad でこのプロジェクトの README を作成してください。
コード、設定、使用例を確認してください。
概要と初めて使う人向けの手順をまとめてください。
```

**成果物の例。** プロジェクトの概要、コピーできる導入手順、実際の用途に合った例を含む README の初稿です。

## 検証

Python 3 があれば、スキルのリポジトリで次のチェックを実行できます。ローカルリンク、アセット、機密情報によく見られる文字列のパターンを検査します。製品の説明、外部リンク、コマンドの動作、表示は別途確認します。

[執筆と出典](references/readme-playbook.md) · [ビジュアル設計](references/visual-design.md) · [検証と引き渡し](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root .
```

## 参考資料

- **Skillshare** の言語切り替え、ページ冒頭の操作リンク、早い段階で製品を見せる構成を参考にしました。 [言語切り替えのソース](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [プロジェクトのページ](https://github.com/runkids/skillshare#readme)
- **Bane Sullivan の README ガイド**は、簡単なインストール手順と最小限の使用例を続けて示す構成の参考です。 [ガイド原文](https://github.com/banesullivan/README)
- **GitHub の書式ドキュメント**は、セクションへのリンクと画像の相対パスの記法を説明しています。 [公式ドキュメント](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
