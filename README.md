# ダビデの世界 — THE WORLD OF DAVID

羊飼いの少年ダビデになって、巨人ゴリアテに挑む 3D アドベンチャーゲームです。
旧約聖書「サムエル記上」16〜17章の物語を、遊びながら学べます。

- **公式サイト**：リポジトリのトップ（`index.html`）
- **ゲーム**：`game/`（ブラウザでそのまま遊べます。インストール・会員登録不要）

## あそびかた

| 操作 | キー |
| --- | --- |
| 移動 / 走る | WASD / Shift |
| 視点 | マウスドラッグ・ホイール |
| 話す・拾う・ゆする | E / Space |
| 竪琴をひく | H |

プレイ時間は約20〜30分。章ごとに自動でセーブされます。

## 中身

```
index.html        公式サイト
img/, v/          サイトの画像・動画
game/index.html   ゲーム本体（three.js）
game/models/      キャラクターモデル（glTF / meshopt 圧縮）
game/bgm/         BGM
```

## ローカルで動かす

モデルを `fetch` で読み込むため、ファイルを直接開くのではなく簡単なサーバー経由で開いてください。

```
python3 -m http.server 8000
# → http://localhost:8000/ （サイト） / http://localhost:8000/game/ （ゲーム）
```

## 使用技術

- [three.js](https://threejs.org/) r160（CDN から読み込み）
- 音声ナレーション：ElevenLabs
