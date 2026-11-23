# 楽天データ更新レポート（2026-11-23）

- 対象モデル: 1131
- 現行年式の実売価格を取得: 467（41%）
- 2027年モデルの出品を検出: 636
- 2027年モデルを新たに自動追加（前年仕様を引き継ぎ）: 5
- ウエスト幅を取得: 今回 296モデル / 累計 484モデル

## 今回自動追加したモデル

- HOLIDAY POP LIVE
- NIDECKER Sensor
- ROSSIGNOL After Hours
- ROSSIGNOL Juggernaut
- ROSSIGNOL One

## 未登録の2027年モデル候補（21件）

既存データに一致しなかった出品です。新作であれば CSV に追記して `npm run import:csv <ファイル>` で取り込んでください。

| ブランド | 出品名 | 価格 |
|---|---|---|
| 011 Artistic | 【全品P10倍!年1回!19日20時～要ENT】2026-2027冬新作 スノーボード 板 011 アーティステック 011 artistic DOUBLE FLY SPIN LT | ¥118,690 |
| ARBOR | 【5%OFF楽天BLACKFRIDAYクーポン】26-27 ARBOR/アーバー CADENCE ケイデンス レディース パーク MELODIE PERRAULT メロディペロー  | ¥75,900 |
| ARBOR | 【ポイントUP楽天BF】26-27 ARBOR/アーバー CADENCE ケイデンス レディース パーク MELODIE PERRAULT メロディペロー スノーボード 板 202 | ¥75,900 |
| BC STREAM | [即出荷] フォローズ限定 26-27 BC Stream スノーボード ビーシーストリーム RIDER'S SPEC DR ライダーズ スペック 161cm 155Wcm 162 | ¥129,800 |
| BC STREAM | [即出荷] 26-27 ビーシーストリーム BC Stream SNOWBOARDS スノーボード RIDER'S SPEC DR ライダーズ スペック 148cm 154cm 1 | ¥129,800 |
| BC STREAM | [即出荷] 26-27 BC Stream SNOWBOARDS ビーシーストリーム スノーボード RIDER'S SPEC DR ライダーズ スペック 148cm 154cm 1 | ¥129,800 |
| CAPITA | 2026-2027冬新作 送料無料 スノー ボード 板 CAPITA キャピタ SB POWDER RACERS スプリングブレイク パウダー レーサー メンズ スノーボード スノ | ¥89,100 |
| DEATH LABEL | 【ポイントUP楽天BLACKFRIDAY】26-27 DEATH LABEL/デスレーベル DEATH SERIES LTD 2×DAYZE デスシリーズリミテッド メンズ スノー | ¥76,230 |
| DEATH LABEL | 【ポイントUP楽天BF】26-27 DEATH LABEL/デスレーベル DEATH SERIES LTD 2×DAYZE デスシリーズリミテッド メンズ スノーボード パーク 板 | ¥76,230 |
| HEAD | スノーボード 板 レディース 単品 head ヘッド HEART 2027モデル スノボー 初心者 ハイブリッド キャンバー ボード ブランド ガールズ お洒落 かわいい グレー | ¥49,900 |
| KORUA | 【ポイントUP楽天BLACKFRIDAY】KORUA shapes/コルアシェイプス STORK BRUSHED STORCH ストークブラッシュド メンズ レディース スノーボー | ¥110,000 |
| RIDE | 【ポイントUP楽天BF】26-27 RIDE/ライド JACOB PRO BURNOUT バーンアウト メンズ レディース スノーボード 板 2027 予約商品 | ¥97,900 |
| ROME | 【ポイントUP楽天BF】26-27 ROME/ローム RENR レネ・リンネカンガス メンズ スノーボード フリーラン パーク 板 2027 予約商品 | ¥89,100 |
| ROME | 【ポイントUP楽天BLACKFRIDAY】26-27 ROME/ローム RENR レネ・リンネカンガス メンズ スノーボード フリーラン パーク 板 2027 予約商品 | ¥89,100 |
| SIMS | SIMS シムス スノーボード 板 【2026-2027】 NUB × NUT-BUTTER | ¥84,150 |
| TJ Brand | 【TJ BRAND】 ティージェイ ブランド 【Flying-V A.B.M. 160cm】 2026-2027 Model スノーボード パウダー | ¥156,200 |
| TJ Brand | 即納★店頭受取OK★[日本正規品]26-27 TJ BRAND ティージェイブランド スノーボード 板 パウダー フリーライド スワローテール FLYING-V P.A.C. 20 | ¥159,500 |
| TJ Brand | 即納★店頭受取OK★[日本正規品]26-27 TJ BRAND ティージェイブランド スノーボード 板 パウダー フリーライド 3Dソール GOLDEN BAT BONZAR 20 | ¥154,000 |
| ThirtyTwo | 【BLACK FRIDAY★要エントリーP10倍＆最大7000円OFF】予約 スノーボード 板 サーティーツー thirtytwo MIDDLE EARTH ミドル アース 26- | ¥102,960 |
| ThirtyTwo | 【BLACK FRIDAY★要エントリーP10倍＆最大7000円OFF】予約 スノーボード 板 サーティーツー thirtytwo VOLCOM MOCLOV ボルコム モロトフ  | ¥94,050 |
| ThirtyTwo | 【BLACK FRIDAY★要エントリーP10倍＆最大7000円OFF】予約 スノーボード 板 サーティーツー thirtytwo XXX FAVA PRO ファーベ プロ 26- | ¥102,960 |

対象外として候補から除いた出品（`src/lib/rakutenMatch.ts` の `DISCOVER_IGNORE`）:

- FIELD EARTH（バックカントリー向け。サイズごとにモデル名が分かれ、仕様が取れない）: 26件
- スプリットボード: 7件
- アルペンボード: 8件

