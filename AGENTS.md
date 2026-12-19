# Kageboshi

主人公と影が上下の画面で同期し、光源でずれる横スクロールアクション (Godot 4.7 / Steam)。仕様・スコープは [documents/PROJECT.md](documents/PROJECT.md) を参照 (SSOT)。

## 制約

- C# (.NET 版 Godot) を導入しない。レンダラを GL Compatibility から変えない。サーバー・計測 SDK を追加しない。Steamworks SDK (GodotSteam 等) は別 ADR で決めてから追加する (根拠: [ADR 0001](documents/adr/0001-godot-gdscript-steam-desktop-no-backend.md))

## 検証方法

ビルド・Godot の起動 (headless を含む)・描画付きの撮影をどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、ゲームのリポジトリの rule `~/.claude/documents/rules/game-repositories-skip-ci-and-noncritical-reviews.md`、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」) に従う ([ADR 0002](documents/adr/0002-follow-user-settings-for-where-to-build-and-verify.md))。下は、このリポジトリに固有の入口だけを書く。

- Godot を起動せずに実行できる検査は `make lint` (gdlint) だけ。人が遊んで確かめる入口は `make run`
- `ci.yml` は PR では自動で動かない (PR の CI の待ちでマージを遅らせないため。#46)。GitHub Actions で確かめる時: 変更を push してから `gh workflow run ci.yml --ref <ブランチ>` で手で起動し、その run の結果で成否を判断して PR 本文に書く。`gh run list --workflow ci.yml --branch <ブランチ> --event workflow_dispatch --commit <push した SHA> -L 1` で run ID を取り (一致する run が一覧に現れるまで待つ。`--commit` を付けないと同じブランチの前の run を拾うことがある)、`gh run watch <run ID> --exit-status` で完了を待ち、失敗したら `gh run view <run ID> --log-failed` と artifact `kageboshi-check-logs` の `tmp/*.log` を読む
- 見た目の確認は、手元で `make screenshot` / `make movie` を実行した時は `tmp/` に出た PNG と mp4 を、Actions で確かめた時は artifact `kageboshi-screenshot-and-movie` を `gh run download <run ID> -n kageboshi-screenshot-and-movie -D tmp/artifact` で取得し、PNG と、mp4 の末尾のフレーム (`<dir>` を手元なら `tmp`、Actions なら `tmp/artifact` として `ffmpeg -y -sseof -1 -i <dir>/movie.mp4 -frames:v 1 <dir>/movie-last.png`) を目視してから完了報告する
- ゲームの見た目・操作・敵・ステージに影響する変更では、テストプレイの録画と静止画 (手元で `make playtest` を実行した時は `tmp/` の `playtest.mp4`・`playtest-*.png`・`playtest.log`、Actions で確かめた時は artifact `kageboshi-playtest` を `gh run download <run ID> -n kageboshi-playtest -D tmp/artifact` で取得したもの) について、録画から一定間隔で切り出したフレーム (`<dir>` を手元なら `tmp`、Actions なら `tmp/artifact` として `ffmpeg -y -i <dir>/playtest.mp4 -vf fps=1 <dir>/frame-playtest-%03d.png`) と静止画 `<dir>/playtest-*.png` を目視する。気づいた問題 (意味の分からない表示・敵の配置・影の重なり・進めない場所など。`playtest.log` のゲームオーバーの記録を含む) を PR body の「テストプレイ」節に書いてから完了報告する (無ければ「無し」と書く)。問題が PR の issue の範囲外なら #17 (公開前チェックリスト) へコメントで送る

各 target の内容と成功条件 (`ci.yml` の run も同じ target を実行する。`GODOT` 未指定時の既定は macOS の `/Applications/Godot.app/Contents/MacOS/Godot`、CI では Linux バイナリを渡す):

| 目的 | コマンド | 成功条件 |
|---|---|---|
| lint | `make lint` (`gdlint scripts/`) | exit 0 |
| アセットインポート (初回・素材追加後) | `make import` | exit 0 (ログは `tmp/import.log`) |
| 起動検証 (メインシーン・スクリプトのロード) | `make check` | exit 0 かつ `tmp/check.log` に `kageboshi boot` が出力され、WARNING / ERROR 行がない |
| ロジック検証 (移動・スクロール・攻撃・敵・体力・同期ボーナスの計算、空を飛ぶ敵の揺れと各ステージの置き方 (地形・地上の敵と重ならず、跳んだ最高点の攻撃が届く高さ)、主人公の見た目の姿の選び方、光源の影響範囲で影の体と攻撃が光源から遠ざかる向きに伸び縮みする計算と光源の置き方、伸び縮みした影の当たり判定 (縮んだ影は低く飛ぶ敵に触れず、伸びた影の足元の隙間を地面を歩く敵が通る) と各ステージの影がよける敵の置き方、画面の遷移表とステージの進行、昼・夕方・夜のステージの置き方、入力割り当て、設定と進行の保存・読み込みと壊れた保存データの扱い、全シーンのロード、ステージごとの BGM の繰り返しと BGM・効果音を鳴らす音量のバス、全素材が `assets/CREDITS.md` に記録されていること) | `make selfcheck` | exit 0 かつ `tmp/selfcheck.log` に `selfcheck OK` が出力され、WARNING / ERROR 行がない |
| 入力統合テスト (キー入力で主人公を動かし、地形との当たり判定・スクロール、移動・ジャンプ・攻撃で主人公の見た目の姿と向きが変わること、影が同じ動き・同じ攻撃・同じ姿をすること、画面ごとの敵の姿、敵を倒す・被弾・ゲームオーバー・同期ボーナス、空を飛ぶ敵にジャンプ中の攻撃が当たって倒れることと触れると被弾すること、光源の影響範囲で縮んだ影が低く飛ぶ敵をくぐり伸びた影の股の下を地面を歩く敵が通って被弾しないことと光源の外では同じ敵に被弾すること、タイトル・ポーズ・リトライ・ステージクリア・設定の画面の遷移と、設定画面での音量・キー割り当ての変更と保存、各ステージの読み込みと最初の位置からゴールまでの到達・次のステージへの進行、BGM がプレイ中だけ鳴ることと攻撃・ダメージ・同期ボーナス・影縫いの効果音を確認) | `make integration` | exit 0 かつ `tmp/integration.log` に `integration OK` が出力され、WARNING / ERROR 行がない |
| headless 検証の一括実行 (lint → check → selfcheck → integration) | `make test` | exit 0 |
| スクリーンショット (タイトル・プレイ開始・ジャンプ・段差・スクロール・ポーズ・左右へ歩く姿・敵・同期ボーナス・ゲームオーバー・空を飛ぶ敵・縮んだ影が低く飛ぶ敵をくぐる姿 (`screenshot-shadow-duck.png`)・伸びた影の股の下を地面を歩く敵が通る姿 (`screenshot-shadow-straddle.png`)・ステージクリア・夕方と夜のステージ・クリアを保存したタイトル・設定画面・壊れた保存データの知らせの見た目。headless の検証では見た目の崩れを検出できない) | `make screenshot` | exit 0 かつ `tmp/screenshot-*.png` が生成される |
| 起動の録画 (操作なしの起動〜タイトルの表示。起動直後の描画崩れ・真っ黒を検出する) | `make movie` | exit 0 かつ `tmp/movie.mp4` が生成され、末尾のフレームの輝度平均が基準以上 (ffmpeg が必要) |
| テストプレイの録画 (タイトルから昼 → 夕方 → 夜の全ステージを、攻撃・ジャンプ・影縫い・引き寄せを使い敵を倒しながら ALL CLEAR まで通して遊ぶ。ステージごとの開始・光源の影響範囲・敵との戦闘・クリアの時点を静止画にも撮る。全ステージを通しても 3 分以内) | `make playtest` | exit 0 かつ `tmp/playtest.mp4` と `tmp/playtest-*.png` が生成され、`tmp/playtest.log` に `playtest OK` が出力され、WARNING / ERROR 行がない (ffmpeg が必要) |
| ゲームをエディタなしで起動 (人が遊んで確かめる入口。アセットのインポートを含み、検査・テストは含まない。引数なしの `make` で実行される) | `make run` (= `make`) | ウィンドウが開きタイトル画面が表示される |
| デスクトップエクスポート | `make build-macos` / `make build-windows` / `make build-linux` / `make build-all` | exit 0 で `build/<platform>/` に成果物が生成される |
| 検査・テストの一括実行 (test → build-all。CI の lint / check-and-export job と同じ内容。引数なしの `make` では実行されない) | `make verify` | exit 0 |

- 画面や状態を追加したら `scripts/dev/screenshot.gd` の `_capture_scenes()` に撮影を足し、入力で変わる振る舞いは `scripts/dev/integration.gd` に検証を足す
- Godot の起動にはすべて `--log-file` を付ける (Makefile の `ENGINE_LOG`)。付けないと Godot が `user://` にログを書こうとし、書き込みを拒否するサンドボックスでは起動に失敗する
- ログは `tmp/*.log` に保存して全文を WARNING / ERROR 検査する (`tail` で切り詰めて判定しない)
- エクスポートには Godot 4.7 の export templates が要る。CI は `.github/actions/setup-godot` が tpz から必要なテンプレートだけを取り出してキャッシュする

## 規約

- コーディング規約は `~/.claude/rules/` の Godot・素材ライセンスの規約と、[.claude/rules/](.claude/rules/) のプロジェクト固有の規約に従う

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
