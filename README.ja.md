<a id="readme-launchpad"></a>

<div align="center">

# ![README Launchpad](assets/launchpad-cover.png)

</div>

<p align="center"><strong>GitHub README の作成・改訂・レビューを支援する Agent Skill</strong></p>

<p align="center">リポジトリを確認し、内容やデモ、導入手順を整え、多言語版も管理できます。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#ワークフロー">ワークフロー</a> · <a href="#インストールと使い方">インストールと使い方</a> · <a href="#ツールの選び方">ツールの選び方</a> · <a href="SKILL.md">スキルの手順</a></p>

導入手順、デモ、多言語版をまとめて保守するリポジトリ向けです。同じ変更が複数の資料に影響するとき、エージェントがそれぞれを確認し、実行・検証できた内容を記録します。

## ワークフロー

### 位置づけと根拠

- **事実と位置づけを確認。** コード、設定、マニフェスト、例から現在の機能を確認します。読者が複数の選択肢を検討するときは、違いを確認し、どの場面で役立つかを説明します。

### 作成・改訂とデモ

- **README を作成・改訂。** 概要、機能、コピーできる導入手順、初回利用の例を構成します。新規作成、全面改訂、部分修正、編集を伴わないレビューに対応します。
- **視覚資料で動作を示す。** 実際のスクリーンショットやコマンド出力、図を選び、該当する実例やデモにリンクします。素材の作成や表示確認は利用できるツールに依存します。

### 翻訳と公開前チェック

- **多言語版を同期。** 指定言語の機能説明、コマンド、ナビゲーション、画像説明を更新し、相互リンクを確認します。
- **検証と引き渡し。** 同梱の Python スクリプトでローカルリンク、アセット、言語の切り替え先、機密情報によく見られる文字列を検査します。外部リンク、実行結果、表示は別に確認し、検証状況を報告します。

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

<details>
<summary>作成例のプレビューを表示</summary>

<p align="center">
  <img src="assets/readme-preview.ja.png" alt="日本語の作成例。README の初稿を依頼する文と、得られる成果を示しています。" width="840">
</p>

</details>

## ツールの選び方

- **ブラウザーでセクションを組み立てる。** readme.so では編集、並べ替え、プレビュー、書き出しができます。 [readme.so](https://github.com/octokatherine/readme.so#readme)
- **CLI でリポジトリから下書きを生成する。** ReadmeAI は複数のモデルサービスとオフラインモードに対応しています。 [ReadmeAI](https://github.com/eli64s/readme-ai#readme)
- **リポジトリ内の根拠をもとにエージェントで作成・レビューする。** github-readme-generator も根拠の確認、引き渡し前の検証、編集を伴わないレビューに対応しています。README Launchpad はデモと翻訳の同期、公開前の素材と出典、検証状況の引き渡しを重視します。 [同種スキルの手順](https://github.com/pekral/github-readme-generator#readme)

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
- **uv** の Highlights は短い機能説明から詳細文書に案内します。このページでも詳細な手順は手引きにまとめています。 [uv Highlights](https://github.com/astral-sh/uv#highlights)
