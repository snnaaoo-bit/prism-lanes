# Prism Lanes

プロセカ風の遊び方をした、オリジナルの6レーン音ゲー（ブラウザ・HTML 1枚）。
キャラ・曲・絵はすべてオリジナル。曲は Web Audio でその場で作る。

- **遊ぶ**: https://snnaaoo-bit.github.io/prism-lanes/ （PC・スマホ・iPad）
- 手元で遊ぶ: `index.html` をブラウザで開く

## 操作

| | キーボード | スマホ |
|---|---|---|
| レーン | `S` `D` `F` `J` `K` `L` | レーンをタッチ |
| フリック（ピンク） | `Space`（`↑` でも可） | レーンを上へはじく |
| 一時停止 | `Esc` | 左上のボタン |

## ノート

- 水色: タップ／黄色: 幅広（かかっているキーのどれでも）
- 緑: 長押し（終わりまで押したまま。終わる0.12秒前より後なら離してもよい）
- ピンク: フリック

## 判定

PERFECT ±50ms / GREAT ±100ms / GOOD ±150ms / それより外は MISS。
スコアは 100万点満点（PERFECT 1・GREAT 0.7・GOOD 0.4 の割合）。S 95万 / A 90万 / B 80万 / C 70万。

## 中身

- `SONGS`: 曲（BPM・調・和音の進行・乱数の種・曲調 `style`）。種が同じなら毎回同じ曲と譜面
  - 曲: Aurora Drive / Petal Signal / Nebula Rush / Candy Hop / Sunny Parade / Lantern Festival / Brave Horizon
  - `style`: `arp` アルペジオ、`clap` 手拍子、`bass` 'pump'・'bounce'、`swing` 跳ね（0〜0.5）、`drums:'taiko'` 和太鼓風、`vib` 笛のような揺れ、`stab` サビの和音の刻み、`keyUp` 2回目のサビからの転調（半音の数）
- 楽器は曲の `inst`（lead / bass / pad / kit）で指定。中身は `VOICES` と `KITS`。`level` は曲ごとの音量

| 曲 | リード | ベース | 伴奏の和音 | ドラム |
|---|---|---|---|---|
| Aurora Drive | 重ねたシンセ | シンセベース | ストリングス | 電子ドラム |
| Petal Signal | グロッケン | ウッドベース | 電子ピアノ | 軽いドラム |
| Nebula Rush | はじくシンセ | 金属的なベース | 合唱 | クラブ風 |
| Candy Hop | ゲーム機風 | ゲーム機風 | ゲーム機風 | ゲーム機風 |
| Sunny Parade | ブラス | チューバ | オルガン | マーチ |
| Lantern Festival | 笛 | 琴 | 笙（しょう） | 和太鼓 |
| Brave Horizon | 歪んだギター | ピック弾き | ストリングス＋ピアノ | ロック |

- 曲選びで曲を押すと試し聞き（最初のサビ12秒）
- EASY はノートがゆっくり流れる（`DIFFS` の `spd`）
- `DIFFS`: 難易度ごとの譜面の作り方（最小間隔・長押しの割合・同時押し・幅・ドラムから足す割合）
- 譜面はメロディ＋ドラムから自動で作る。レーンは音の高さで決める
- 時刻はすべて音の時計（`AudioContext.currentTime`）が基準。`settings.offset` で補正
- 記録と設定は localStorage（使えない環境でも止まらない）

変更履歴は `CHANGELOG.md`。
