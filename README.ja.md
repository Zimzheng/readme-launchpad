<div align="center">

# README Launchpad

</div>

<p align="center"><strong>AI エージェントで、実際に使える GitHub README を作成</strong></p>

<p align="center">リポジトリを確認し、ページを構成し、実際の成果を示して、多言語版を整えます。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#インストールと使い方">インストールと使い方</a> · <a href="#利用シーン">利用シーン</a> · <a href="SKILL.md">スキルの手順</a></p>

<p align="center">
  <a href="#readme-レビューを試す">
    <img src="assets/readme-preview.ja.png" alt="日本語 README の表示例。コピーできるレビュー依頼と、得られる結果を示しています。クリックすると使い方に移動します。" width="840">
  </a>
</p>

## インストールと使い方

README Launchpad は [Agent Skill](https://agentskills.io/specification) です。スキルのディレクトリ一式を利用中のアシスタントが読み込む場所に置き、その環境の方法で呼び出します。レビューにはリポジトリの読み取り権限が必要です。編集、コマンド実行、公開の可否は、ホストの機能とタスクに付与された権限によって決まります。

### インストール例 · Codex

Git を用意し、macOS、Linux などの互換シェルで実行します。クローン先は [Codex のユーザースキル用ディレクトリ](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) です。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

すでに Git でクローン済みの場合は、そのディレクトリで `git pull --ff-only` を実行してください。

### README レビューを試す

```text
readme-launchpad でこの README をレビューしてください。
インストールや初回利用に影響する問題を優先してください。
リポジトリ内の根拠を確認し、編集前に改善案を示してください。
```

**得られる結果。** 優先順位付きの指摘一覧です。各項目に該当箇所、リポジトリ内の根拠、修正案が含まれます。

## 利用シーン

- **新規作成・全面改訂** · コードと例から機能を確認し、概要、デモ、インストール、初回利用の流れを組み立てます。
- **部分修正** · 指定箇所を改訂し、必要に応じて関連するリンク、例、翻訳を更新します。
- **レビュー・公開準備** · 分かりにくい手順、実行できないコマンド、根拠が不明な説明を見つけます。公開素材を確認し、取り入れた要素の出典もたどります。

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
