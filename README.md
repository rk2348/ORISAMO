# オリサモ（ORISAMO / オリジナルサモナー）

**QRコード付きの紙のカードからキャラクターを生み出して戦わせる、3対3の自動バトルゲーム。** 「描いたカードが、スタジアムで動き出す。」

> 🎪 **IoAプロジェクト × アーツカウンシル金沢 共同企画** で、ワークショップとして開催しました。

![タイトル画面](docs/readme/orisamo-title.jpg)

## 概要

スマホで描いたイラストを撮影して切り抜き、名前をつけると、キャラクターの能力が決まり Firebase に保存されます。印刷したカードのQRコードをスマホで読み取って対戦に参加すると、そのキャラクターが3Dのスタジアムに呼び出されて戦います。

| 項目 | 内容 |
| --- | --- |
| ジャンル | カードから生まれるキャラクターの 3 対 3 自動バトル |
| 発表の場 | IoAプロジェクト × アーツカウンシル金沢 共同企画（ワークショップ） |
| 制作 | 約 2 か月 / 1 人 |
| 担当 | フロントエンド、バックエンド、デザインまで全般をひとりで担当 |
| 技術 | Unity 6 / C# / Firebase Realtime Database / JavaScript / QRコード |

## ゲーム画面

![バトルの様子](docs/readme/orisamo-play.gif)

▶ [プレイ動画（mp4・約16秒）](docs/readme/orisamo-play.mp4)

毎ターン「強・普・弱」で攻撃と防御がぶつかり合い、同じ手ならあいこになって、次の攻撃の威力が上がります。上の動画は、Unity 上で CPU 同士のデモ対戦（F5）を録画したものです。

## 工夫したところ

- **紙のカードがそのままキャラクターになる**：カードごとのシード値から能力・属性・スキルが決まり、Firebase に保存されます。印刷したカードのQRを読み取れば、同じキャラクターがいつでも呼び出されます。
- **6 つの属性と相性**：火→風→地→水→火の 4 すくみに、光と闇がお互いに強い関係を加えました。有利は 1.5 倍、不利は約 0.67 倍のダメージ倍率です。
- **突然変異のレアカード**：確率（5%）で能力が上がり、名前に ★ が付きます。


---

## 遊び方の流れ

1. **カードを作る（スマホ・Webページ `docs/`）**：別の紙に描いたイラストを撮影（または画像を読み込み）し、キャラクターを囲んで切り抜き、名前を入力して登録します。能力・属性・スキルはカードのシード値から決まり、Firebase Realtime Database の `/characterByCard/{cardId}` に保存されます。
2. **カードを印刷する**：登録が終わると、イラスト・名前・能力値・スキル・対戦用QRを載せたカードをA4で印刷（またはPDF保存）できます。手順は [カードの印刷手順](docs/PRINTING.md) を参照してください。
3. **対戦に参加する**：スマホでカードのQRを読み取って「対戦する」を選ぶと、会場PC（Unity）の対戦受付に2人分が揃い、バトルが始まります。
4. **対戦する**：毎ターン、両プレイヤーがスマホから「強・普・弱」を選びます。PC（Unity）は結果を3Dスタジアムで演出して表示します。
5. **ほかの遊び方**：タイトルの「登録カード一覧」で登録済みカードを見たり、登録カード同士のCPUトーナメント（4/8/16人）を行ったりできます。

## 6つの属性

火・風・地・水・光・闇の6属性です。火→風→地→水→火の4すくみに、光と闇がお互いに強い関係を加えています。有利は1.5倍、不利は約0.67倍のダメージ倍率です。実装は `ElementType.cs` と `ElementAffinity.cs` にあります。

## シーン構成

Build Settings に登録しているシーンは次の3つです。

| シーン | 役割 |
|---|---|
| `Title` | タイトル。バトル、登録カード一覧、QRコード作成（開発者用）へ進む |
| `QRCreation` | カードID+シード値だけのQRコードを作る開発者用の画面（`CharacterCreationManager.cs`） |
| `Battle` | 対戦受付、バトル、トーナメントの表示 |

ESCキーでタイトルに戻れます（`ReturnToTitleOnEscape.cs`）。

## 主なスクリプト（`Assets/Scripts`）

| ファイル | 役割 |
|---|---|
| `TitleManager.cs` / `TitleScreenView.cs` | タイトル画面の制御と見た目 |
| `BattleManager.cs` | バトルの進行役。3Dスタジアムでの演出と進行 |
| `BattleRules.cs` | 対戦ルールの計算（ダメージ、先攻の決め方、引き分け判定など） |
| `BattleQueueIntake.cs` / `BattleSlotsRecord.cs` | スマホ2台分の対戦登録が揃うのを待つ対戦受付 |
| `BattleTurnSync.cs` | 各ターンの「強・普・弱」の選択をFirebase経由でスマホから受け取る |
| `ElementType.cs` / `ElementAffinity.cs` | 6属性と相性（ダメージ倍率） |
| `CharacterStats.cs` / `CharacterSkill.cs` | キャラクターの能力・属性・スキル・突然変異 |
| `QRCardData.cs` / `QRCodeGenerator.cs` | QRに入れるカード情報と、QRコード画像の生成（ZXing.Net） |
| `FirebaseRest.cs` | Firebase Realtime Database への読み書き（REST） |
| `FirebaseCharacterRecord.cs` / `FirebaseCharacterMapper.cs` | Firebaseの保存データとゲーム内データの変換 |
| `RegisteredCards.cs` / `CardGalleryView.cs` | 登録カードの取得と一覧表示 |
| `CardRecords.cs` | カードごとの戦績（勝ち・負け・引き分け）を `/cardStats/{cardId}` に記録 |
| `Tournament.cs` / `TournamentBracketView.cs` | CPUトーナメントの進行と組み合わせ表 |
| `PhotoSculpture.cs` / `Fighter3D.cs` | 切り抜き写真を厚みのある立体にして立たせる |
| `Stadium.cs` / `StadiumKit.cs` / `StadiumCamera.cs` | 3Dスタジアムと中継カメラ（素材ファイルを使わず、コードで生成） |
| `ElementalEffects.cs` / `OrisamoAudio.cs` | 属性ごとのエフェクトと、効果音・BGM（実行時に合成） |
| `DisplayPresence.cs` / `KeepRunningInBackground.cs` | PCの画面が開いていることをスマホへ知らせる信号と、バックグラウンドでの動作維持 |
| `SeededRandom.cs` | スマホ側（`docs/app.js`）と同じ乱数列を返すC#版 |

## セットアップ

1. Unity 6（6000.3.12f1）でこのフォルダを開きます。
2. QRコード生成にZXing.Netを使います。`Player Settings > Scripting Define Symbols` に `ORISAMO_ZXING` が入っていることを確認してください（導入していなくてもコンパイルは通りますが、QR生成は動きません）。
3. Firebaseの接続先（databaseUrl、apiKey、tableId）は `Resources/FirebaseSettings.json` で設定します。複数卓で同時に動かすときは、起動引数 `-table <卓ID>` で卓IDを指定できます。
4. Firebaseのセキュリティルールは、リポジトリの `database.rules.json` に定義しています。
5. シーン `Title` を開いて再生します。

## 設計書

企画と仕様は `deliverables/ORISAMO_企画書.docx` と `deliverables/ORISAMO_システム設計書.docx` にまとめています。

## カスタマイズしやすいポイント

- 属性の相性の強さ：`ElementAffinity.cs` の `AdvantageMultiplier`（1.5倍）/ `DisadvantageMultiplier`（約0.67倍）
- 突然変異の発生率・倍率：`CharacterStats.cs` の `MutationChance`（5%）/ `MutationMultiplier`（1.5倍）。`docs/app.js` 側にも同じ値があるので、揃えて変更してください
- ステータスの乱数レンジ：`CharacterStats.AssignRandomStats()`（Unity側）と `docs/app.js` の `generateCharacterStats()`（実際にスマホで使われる）の両方
- スキルの種類・効果：`CharacterSkill.cs` の `SkillType`と、`docs/app.js` の `SKILL_TYPES` に同じ名前で足す（Firebaseには名前で保存されるため、既存の項目名は変えない）
- ターンごとの演出間隔：`BattleManager` の `turnInterval`
- データ構造のバージョン：`CharacterStats.cs` / `QRCardData.cs` の `CurrentDataVersion`
- 開発者画面（QRコード作成）ボタンの表示/非表示：`TitleManager.cs` の `showDeveloperMode`
- タイトルへの戻り先シーン名：`ReturnToTitleOnEscape.cs` の `titleSceneName`
