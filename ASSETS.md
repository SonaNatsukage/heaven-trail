# 素材記録

## 世界観

ユーザーが作成した「徳ポイントで転生を管理する、無機質な天国」。
https://zeta-ai.io/ja/plots/dcece1d2-09fb-4188-b3e3-258880293375/profile

ゲームの会話・選択肢は、この世界観をもとに今回作成した第0話用シナリオです。

## 画像

かみさまの画像はユーザーが使用を許可した `C:\Users\warui\Dropbox\picture\AI` からコピーしました。原本は変更していません。人物の割り当ては設定と画像の見た目に基づきます。

| ゲームのファイル | 元ファイル | 配役 |
| --- | --- | --- |
| public/images/adv/god.png | normal.png | かみさま |
| public/images/adv/yu.png | d9bcb25c-a2b8-43f3-975d-ede2dee5db5a.png | ゆう |
| public/images/adv/mahiru.png | f20c75c3-cf13-49ec-98ff-eb787d98b0e6.png | まひる |
| public/images/adv/yoru.png | 6e9b737a-e13b-4b22-abf1-3d472287c8ee.png | よる |
| public/images/adv/yume.png | b1d7b6fd-50d3-4a6c-a5a3-4d3659fdcc98.png | ゆめ |

## 音楽・効果音

このゲームのために作成したオリジナルの合成音源。既存曲・外部サンプル・外部音源サービスは使用していません。

- reception.wav — 白い窓口。32秒、ステレオ、ループ。
- cafe.wav — カップの向こう。32秒、ステレオ、ループ。
- quiet.wav — 忘れる前に。32秒、ステレオ、ループ。

生成元: scripts/generate-audio.mjs。音符・和音を組み、倍音とエンベロープ、短いディレイで音色を生成。
効果音は src/sound.js でWeb Audioを使って生成（決定、加点、減点、ベル、紙、受付印、カップ）。
外部音源のライセンス契約や帰属表示はありません。ユーザーはこのプロジェクトの音源と生成コードを編集・再生成できます。

## 立ち絵の更新（2026-10-18）

ゆうv1・まひるv1・よるv1・ゆめv4を内蔵画像生成ツールで制作し、public/images/adv の各人物PNGへ反映。上表は初期素材の記録。かみさまは初期素材を維持。人物設定と参照元は CHARACTER_DESIGN.md、生成指示は docs/art を参照。


## ゆうの座り絵（レビュー反映）

public/images/adv/yu-seated.png に、ユーザー提供の d9bcb25c-a2b8-43f3-975d-ede2dee5db5a.png を再採用。足の不自由さに合わせて会話中も座位とする。生成した立位の yu.png は比較用に保持し、現行ゲームからは参照しない。
`public/images/adv/yu-seated-v2.png`: 元のゆうの座り絵を image_gen で透過・右端補完。生成指示は docs/art/yu-seated-v2-prompt.txt。元画像と旧立ち絵は保存。

`public/audio/trial/*.wav`: Gemini TTSによるAI生成キャラクターボイス。ゆう=Achernar、まひる=Sulafat、ゆめ=Kore。台詞は `src/trial-data.js`、声の設計は `docs/voice-audition.json`、生成処理は `scripts/generate-trial-voices.mjs`、生成済みのモデル名・声名・ハッシュは同フォルダーの `manifest.json`。現時点で2/23本、残りは無料枠回復待ち。ゲーム内音声設定にAI生成の表記あり。

## 6人の画風改定（2026-12-29）

今回のユーザー添付 `1-貼り付けた画像-1.jpg` を画風参照に、内蔵image_genで透過PNGを生成した。画像1は画風、既存人物画像は同一人物性の参照。画像2〜7はZetaのユーザー作成設定・状況例の参照で、絵の生成には使用していない。外部画像の検索や取得は行っていない。

| 現行画像 | 生成原本のファイル名 | 備考 |
| --- | --- | --- |
| public/images/adv/god.png | exec-be350fec-8921-4968-a0f5-01b702d247bc.png | 旧人物の画風改定 |
| public/images/adv/mahiru.png | exec-adfb085d-8f48-4dbf-a369-7cfd40b78111.png | 旧人物の画風改定 |
| public/images/adv/yu-seated-v3.png | exec-19c900f3-63da-449b-b25e-7bd33caed358.png | 座位を維持 |
| public/images/adv/yoru.png | exec-a60eac27-e781-4830-b1c9-c63171dc35e8.png | 旧人物の画風改定 |
| public/images/adv/yume.png | exec-39f59151-1e15-4b81-a574-8319d2a7083c.png | 座位を維持 |
| public/images/adv/asa.png | exec-7cdcd826-d098-4af0-975b-d9ab5aa731f8.png | 新規人物案 |

全6枚は1024×1536、RGBA、アルファチャンネルあり。原本はCodexの生成画像フォルダーに保持し、加工せずプロジェクトへコピーした。生成プロンプトは `docs/art/2026-12/`。旧版のかみさま・まひる・よる・ゆめはGit履歴から復元可能。ゆう旧版は比較用にファイルも保持し、現行の2つの会話エンジンは `yu-seated-v3.png` を参照する。

`public/images/characters/yume/normal.png` はユーザー指定により削除。初期素材の来歴を示す本書冒頭の表は過去の記録であり、現行ファイルの参照ではない。Zetaページへの画像アップロードは行っていない。
