# 0002. ビルドと動作確認をどのマシンで行うかは、このリポジトリで決めず、ユーザー設定に従う

## Status

Accepted (2026-12-19)。[0001](0001-godot-gdscript-steam-desktop-no-backend.md) のうち、ビルド・描画付きの検証の実行場所についての記述を置き換える

## Context

- 0001 は、開発マシン (macOS) の負荷を下げるため、ビルド・描画付きの検証を GitHub Actions で行いたいと書いた。AGENTS.md の検証方法は、これを「このマシンでは実行せず GitHub Actions に任せる」「このマシンで実行してよいのは `make lint` だけ」「private に変えたら Devin で確かめる」と書いていた
- owner は、どのマシンでビルド・テスト・動作確認を行うかを、全リポジトリ共通の設定 (ユーザー設定) で決めている。同じ決まりをユーザー設定とリポジトリの 2 か所に書くと、ユーザー設定を変えた時にリポジトリの方だけが古く残り、agent が古い方に従う (bannzai/castle の issue https://github.com/bannzai/castle/issues/4575 )
- owner は 2026-12-19 に「各リポジトリで、ユーザー設定と違うmacOSのポリシーが書いてある場合は削除。特別な理由がある場合はそのまま」「このリポジトリでもユーザー設定を優先すること」と指示した

## Decision

- ビルド・Godot の起動 (headless を含む)・描画付きの撮影をどのマシンで動かすかを、このリポジトリの文書で決めない。ユーザー設定 (`~/.claude/CLAUDE.md`、ゲームのリポジトリの rule、verify skill の「実行場所の判定」) に従う
- AGENTS.md の「検証方法」には、このリポジトリに固有の入口 (Makefile の target・`ci.yml` の手での起動と run の取り方・artifact の取り出し方) だけを書く
- レンダラを GL Compatibility にする 0001 の決定は変えない (CI の Xvfb + llvmpipe でも描画できることは、Actions で確かめる時の前提として残る)

## Consequences

- ユーザー設定が変わった時に、このリポジトリの文書を直さなくても新しい決まりが効く
- 実行場所の判断はユーザー設定の手順に従うため、このリポジトリの文書だけを読んでも、どこで動かすかは分からない
