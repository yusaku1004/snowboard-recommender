# 楽天データ更新レポート（2026-11-30）

- 対象モデル: 1131
- 現行年式の実売価格を取得: 444（39%）
- 2027年モデルの出品を検出: 638
- 2027年モデルを新たに自動追加（前年仕様を引き継ぎ）: 6
- ウエスト幅を取得: 今回 297モデル / 累計 486モデル

## 今回自動追加したモデル

- ACC MOVERZ
- ARBOR A-Frame
- ELAN SPIKE
- TORQREX WYVERN
- WHITESPACE MAAX
- WHITESPACE MONTANO

## 未登録の2027年モデル候補（21件）

既存データに一致しなかった出品です。新作であれば CSV に追記して `npm run import:csv <ファイル>` で取り込んでください。

| ブランド | 出品名 | 価格 |
|---|---|---|
| 011 Artistic | 2026-2027冬新作 送料無料 スノーボード 板 011 アーティステック 011 artistic DOUBLE FLY SPIN LTD ダブルフライ スピン リミテッド  | ¥118,690 |
| ACC | スノーボード 板 メンズ 単品 ACC エーシーシー MINORITY ラントリ 2027 スノボ ブランド グラトリ カービング ボード キャンバー パーク お洒落 かっこいい  | ¥78,430 |
| ACC | 日本正規品 スノーボード 板 アジアン カン コントローラーズ エーシーシー ACC MINORITY マイノリティ メンズ レディース 26-27 | ¥84,700 |
| ARBOR | 26-27 ARBOR/アーバー CADENCE ケイデンス レディース パーク MELODIE PERRAULT メロディペロー スノーボード 板 2027 | ¥75,900 |
| ARBOR | 【★スーパーSALE割引対象★】26-27 ARBOR/アーバー CADENCE ケイデンス レディース パーク MELODIE PERRAULT メロディペロー スノーボード 板 | ¥68,310 |
| BATALEON | BATALEON バタレオン MOJO 2027 スノーボード 板 メンズ 単品 キャンバー ディレクショナルツイン | ¥69,300 |
| BC STREAM | [即出荷] フォローズ限定 26-27 BC Stream スノーボード ビーシーストリーム RIDER'S SPEC DR ライダーズ スペック 161cm 155Wcm 162 | ¥129,800 |
| BC STREAM | [即出荷] 26-27 ビーシーストリーム BC Stream SNOWBOARDS スノーボード RIDER'S SPEC DR ライダーズ スペック 148cm 154cm 1 | ¥129,800 |
| BC STREAM | [即出荷] 26-27 BC Stream SNOWBOARDS ビーシーストリーム スノーボード RIDER'S SPEC DR ライダーズ スペック 148cm 154cm 1 | ¥129,800 |
| CAPITA | 2026-2027冬新作 送料無料 スノー ボード 板 CAPITA キャピタ SB POWDER RACERS スプリングブレイク パウダー レーサー メンズ スノーボード スノ | ¥89,100 |
| DEATH LABEL | 26-27 DEATH LABEL/デスレーベル DEATH SERIES LTD 2×DAYZE デスシリーズリミテッド メンズ スノーボード パーク 板 2027 | ¥76,230 |
| DEATH LABEL | 26-27 DEATH LABEL/デスレーベル BONELESS ボンレス PJ GUSTAFSSON メンズ スノーボード ジブ グラトリ 板 2027 | ¥84,150 |
| HEAD | スノーボード 板 レディース 単品 head ヘッド HEART 2027モデル スノボー 初心者 ハイブリッド キャンバー ボード ブランド ガールズ お洒落 かわいい グレー | ¥49,900 |
| JONES | 【11/30まで★要エントリーでP10倍】予約 26-27 スノーボード 板 ジョーンズ フリーカーバー JONES Men’s Stratos Ltd Far East Limi | ¥118,800 |
| JONES | ネコポス発送！ 送料無料 ネックウォーマー JONES ジョーンズ NECKWARMER フェイスマスク メンズ レディース ユニセックス ネックウォーマー ネックゲイター スノー | ¥4,752 |
| KORUA | KORUA shapes/コルアシェイプス STORK BRUSHED STORCH ストークブラッシュド メンズ レディース スノーボード パウダー カービング 板 2027 予 | ¥110,000 |
| RIDE | 26-27 RIDE/ライド JACOB PRO BURNOUT バーンアウト メンズ レディース スノーボード 板 2027 予約商品 | ¥97,900 |
| SIMS | SIMS シムス スノーボード 板 【2026-2027】 NUB × NUT-BUTTER | ¥84,150 |
| TJ Brand | 【TJ BRAND】 ティージェイ ブランド 【Flying-V A.B.M. 160cm】 2026-2027 Model スノーボード パウダー | ¥156,200 |
| TJ Brand | 即納★店頭受取OK★[日本正規品]26-27 TJ BRAND ティージェイブランド スノーボード 板 パウダー フリーライド スワローテール FLYING-V P.A.C. 20 | ¥159,500 |
| TJ Brand | 即納★店頭受取OK★[日本正規品]26-27 TJ BRAND ティージェイブランド スノーボード 板 パウダー フリーライド 3Dソール GOLDEN BAT BONZAR 20 | ¥154,000 |

対象外として候補から除いた出品（`src/lib/rakutenMatch.ts` の `DISCOVER_IGNORE`）:

- FIELD EARTH（バックカントリー向け。サイズごとにモデル名が分かれ、仕様が取れない）: 22件
- スプリットボード: 7件
- アルペンボード: 6件

