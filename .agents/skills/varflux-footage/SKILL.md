---
name: varflux-footage
description: VarFlux のスロットへ読み込むコードフッテージを作成、修正、移植するときに使う。p5.js、Three.js、GLSL、ISF ジェネレーターによる映像生成コードを対象とする。入力映像を加工するエフェクトやトランジションを作る場合は varflux-effect スキルを使う。
---

# varflux-footage

VarFlux のスロットに配置して映像そのものをリアルタイムに生成するコードフッテージの仕様を定めます。p5.js、Three.js、GLSL、ISF の言語構文や標準 API はそれぞれの公式仕様に従い、ここでは VarFlux 固有の実行環境、注釈、入出力、制約だけを説明します。合成映像を加工するエフェクトやトランジションを作る場合は `varflux-effect` スキルを使ってください。

## 最新版の確認

作業を始める前に、このスキルに更新がないかを必ず確認します。

```sh
npx -y skills update varflux-footage -y
```

上のコマンドで最新版へ更新してから、このファイルを最後まで読み直してください。過去の会話やメモリに残った古い仕様には従わず、更新後の記述を優先します。スキルの内容をメモリに保存しないでください。

## スロットの仕組みと対応形式

VarFlux は、複数のレイヤーに並べたスロットの映像をリアルタイムに切り替え、合成して `OUT` へ出力する VJ アプリケーションです。本番中の映像を止めないため、例外で停止させないこと、意図しない黒画面を出さないこと、既定の 1920×1080 と 60 fps でフレーム落ちさせないことが求められます。

- レイヤーは映像を下から順に重ねる階層で、不透明度、ブレンドモード、トランジション、レイヤーエフェクトを持ちます。
- スロットは各レイヤーに並ぶ素材のマスです。`ASSET BIN` や外部フォルダーからコードファイルをドラッグアンドドロップして配置できます。同じレイヤーで同時に再生されるスロットは通常 1 つで、トランジション中だけ切り替え元と切り替え先の 2 つが描画されます。
- 別スロットや空状態から対象スロットへ切り替える操作を選択と呼び、再生中の同じスロットをもう一度クリックや MIDI Note で押す操作を再トリガーと呼びます。
- 右パネルの `SLOT` タブではコード編集、抽出したノブの操作、再生モードの変更、組み込みのカラーキーとルミナンスキーの設定を行えます。実行ログやエラーは `SLOT LOG` タブに表示されます。
- 元ファイルを外部エディターで保存すると変更が自動で取り込まれます。`SETTINGS` の `Auto-run` が有効なら保存と同時に反映され、無効なら `SLOT` タブの `RUN` を押した時点で反映されます。抽出したノブは `MIDI` タブの `Learn` や `MACRO` タブのマクロノブと LFO に割り当てられます。

ソースファイルはすべて UTF-8 で保存し、サイズの上限は 1 MiB である 1,048,576 バイトです。

| 形式               | 拡張子                 | 判定条件                                                                                                | 主な用途                                         |
| ------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| GLSL               | `.frag` または `.glsl` | 先頭が ISF の JSON コメントでない                                                                       | 数式で描く 2D 表現やレイマーチング               |
| p5.js              | `.js`                  | Three.js の判定条件に当てはまらない `.js`                                                               | 2D 図形、タイポグラフィ、状態を持つ描画          |
| Three.js           | `.js`                  | 先頭 2,000 文字以内に `// @varflux threejs` があるか、`function setup(THREE` または `draw(THREE` がある | 3D シーン、メッシュ、オフスクリーン描画          |
| ISF ジェネレーター | `.fs`                  | 先頭が `/*{ ... }*/` で、フィルター用やトランジション用の画像入力を持たない ISF v2                      | マルチパス、履歴保持、他レイヤーや音声画像の参照 |

- Three.js のファイルには、先頭 2,000 文字以内に必ず `// @varflux threejs` を書きます。関数引数だけでも実行はできますが、`ASSET BIN` の種別バッジ表示はこの注釈で判定するためです。
- ISF ヘッダー付きの `.frag` や `.glsl` も ISF ジェネレーターとして扱われます。ISF でカスタム頂点シェーダーを使うときは同じフォルダーに同名の `.vs` を置きます。GLSL では `.vs` を使えません。

## ヘッダー注釈と再生モード

注釈は `//` の行コメントで書きます。ISF 形式だけは先頭が `/*{ ... }*/` である必要があるため、JSON コメントの直後に書きます。大文字と小文字は区別せず、引数のクォートは省略しても付けても構いません。同じ注釈が複数行あるときは最後の行が使われます。

```javascript
// @title(TRUCHET PULSE)
// @mode(loop)
```

| 注釈                                                  | 対象形式          | 仕様                                                                                                                                                                                                                     |
| ----------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `// @title(名称)`                                     | 全形式            | スロットの表示名を指定します。省くと拡張子を除いたファイル名になります。                                                                                                                                                 |
| `// @mode(loop)` または `// @mode(oneShot)`           | 全形式            | 再生モードを指定します。省くと `loop` になります。`// @oneshot` や `// @loop` の形は認識されません。                                                                                                                     |
| `// @resolution(値)`                                  | p5.js と Three.js | 描画解像度を指定します。`0.5`、`1/4`、`25%` のような `0.01` から `1.0` までの倍率か、`320, 180` や `320x180` のような `1` から `7680` までの固定寸法を書けます。アスペクト比を保って拡大表示され、余白は透明になります。 |
| `// @sampling(linear)` または `// @sampling(nearest)` | p5.js と Three.js | 拡大表示するときの補間方法を指定します。省くと `linear` になり、ドットを残したいときは `nearest` を指定します。                                                                                                          |

- `loop` では、同じスロットを再トリガーしても再生をリセットせず `triggerCount` だけが増えます。GLSL と ISF は別スロットへ切り替えて戻ったときも経過時間を保ちます。p5.js と Three.js は非表示のあいだブラウザ資源を解放するため、別スロットから戻ったときはコードが再起動して `triggerCount` だけが引き継がれます。
- `oneShot` では、別スロットからの再選択でも同じスロットの再トリガーでも経過時間とフレーム番号が `0` に戻り、p5.js と Three.js はコード全体が再実行され、ノブの値も初期リセット値へ戻ります。

## ノブ定義と初期値

p5.js、Three.js、GLSL では、宣言と同じ行の末尾か直前の行の `//` コメントに `@range(min, max, step)` を書くとノブとして抽出されます。宣言とのあいだに空行があると抽出されません。`step` を省くと `0.01` になり、同名の宣言が複数あるときは最初の 1 つだけが使われます。

```javascript
let pulse_speed = 3.2; // @range(0.5, 8, 0.1)
// @range(-10, 10, 0.5)
let offset_x = 0;
```

```glsl
uniform float ring_density; // @range(4.0, 40.0, 0.5)
```

形式ごとに抽出対象の書き方、読み込み時の初期値、`oneShot` でのリセット値が異なります。

| 形式               | 抽出対象                                    | 読み込み時の初期値         | `oneShot` でのリセット値 |
| ------------------ | ------------------------------------------- | -------------------------- | ------------------------ |
| p5.js と Three.js  | 符号なし数値リテラルで初期化した `let` 宣言 | コードに書いた数値リテラル | `(min + max) / 2`        |
| GLSL               | 単独の `uniform float <name>;` 宣言         | `min`                      | `(min + max) / 2`        |
| ISF ジェネレーター | JSON ヘッダー `INPUTS` の各要素             | 各要素の `DEFAULT`         | 各要素の `DEFAULT`       |

- p5.js と Three.js では、`const`、`var`、分割代入、計算式、`let x = -1` のような負数リテラルからはノブが抽出されません。負の範囲を扱いたいときは `@range(-5, 5, 0.1)` のように範囲側に負数を書き、初期値は `0` 以上の数値リテラルにします。
- GLSL では、`@range` のない `uniform float` はノブにならず常に `0.0` です。`@range` を付けた変数も読み込み時は `min` から始まるため、`0.0` で画面が消える倍率や分割数は `min` を正の値にするか、シェーダー内で基準値に足して使います。
- ノブ変数は毎フレームの描画直前にホスト側の値で上書きされます。コード内で代入しても次フレームで戻るため、内部状態には別の変数を使ってください。

## アプリ状態の参照

テンポ、音量、MIDI、解像度、再トリガー回数は、読み取り専用の `varflux` オブジェクトまたは組み込み uniform から取得します。JavaScript で `varflux` のプロパティを書き換えたり削除したりすると `TypeError` が発生して描画が止まります。

| 情報               | p5.js と Three.js の `varflux.`                  | GLSL と ISF の uniform                 | 内容                                                                   |
| ------------------ | ------------------------------------------------ | -------------------------------------- | ---------------------------------------------------------------------- |
| BPM                | `transport.bpm`                                  | `bpm`                                  | 現在のテンポで 20 から 300 までの数値                                  |
| 拍位置             | `transport.beatpos`                              | `beat`                                 | 4 拍子の拍位置で `0.0` 以上 `4.0` 未満を周回                           |
| 通算小節番号       | `transport.barcnt`                               | なし                                   | 4 拍ごとに増える `0` 始まりの小節番号                                  |
| 再生状態           | `transport.playing`                              | なし                                   | トランスポートが再生中かどうかを表す真偽値                             |
| 全体音量           | `audio.rms`                                      | `audioRms` または `audioLevel`         | `0.0` から `1.0` までの RMS 音量                                       |
| 帯域別音量         | `audio.bass`、`audio.mid`、`audio.treble`        | `audioBass`、`audioMid`、`audioTreble` | 低域、中域、高域それぞれの `0.0` から `1.0` までの音量                 |
| 周波数スペクトル   | `audio.spectrum`                                 | なし。ISF は `audioFFT` 入力を使う     | 周波数帯ごとの振幅を持つ `Float32Array`                                |
| 直近の MIDI 入力   | `midi.last_note`、`midi.last_cc`                 | なし                                   | `{ note, velocity, channel }`、`{ cc, value, channel }`、または `null` |
| MIDI CC 現在値     | `midi.getCC(cc)`                                 | なし                                   | 指定した CC 番号 `0` から `127` までの現在値                           |
| 描画解像度と FPS   | `project.width`、`project.height`、`project.fps` | 2 次元ベクトルの `resolution`          | スロットの実際の描画幅、高さ、目標 FPS                                 |
| 再トリガー回数     | `triggerCount`                                   | 整数の `triggerCount`                  | 選択中のスロットを再トリガーした累計回数                               |
| 経過時間とフレーム | p5.js は `millis()` と `frameCount`              | 秒単位の `time` と整数の `frame`       | スロット開始からの経過時間とフレーム番号                               |

無音のときは `audio` 系の値がすべて `0` になります。無音でも時間や拍だけで映像が成立するように組み、音量は急な跳ねを抑えるため線形補間などで滑らかにしてから反映します。

## 形式ごとの仕様

### p5.js

p5.js v2 の公式仕様に準拠します。p5.js v2 では `preload()` が廃止されているため、素材の読み込みには `async function setup()` と `await` を使います。

```javascript
// @title(EXAMPLE PULSE)
// @mode(loop)

let pulse_speed = 1.5; // @range(0.1, 6, 0.1)
let smoothed_bass = 0;

function setup() {
  createCanvas(canvas_width, canvas_height);
  pixelDensity(1);
}

function draw() {
  background(0);
  smoothed_bass = lerp(smoothed_bass, varflux.audio.bass, 0.2);
  let radius = (120 + sin(millis() * 0.001 * pulse_speed) * 40) * (1 + smoothed_bass);
  noFill();
  stroke(255);
  circle(width / 2, height / 2, radius);
}

function onTrigger() {
  smoothed_bass = 1;
}
```

- コード全体が 1 つの関数スコープ内で評価されます。`setup`、`draw`、標準のマウスやキーボードのイベント関数に加えて、スロットが開いた直後に 1 回呼ばれる `onSelect()` と、再トリガー時に呼ばれる `onTrigger()` を定義できます。関数の外で `return` を書くと起動に失敗します。
- グローバルの `canvas_width` と `canvas_height` にスロットの描画解像度が渡されます。`windowWidth` と `windowHeight` は一致しないため、`createCanvas(canvas_width, canvas_height)` と `pixelDensity(1)` を必ず指定します。初期状態のキャンバスは透明なので、下位レイヤーを透かさない場合は毎フレーム `background()` で塗ります。
- 単一の関数スコープで動くため、`scale`、`color`、`hue`、`saturation`、`brightness`、`alpha`、`dist`、`random`、`noise`、`text`、`line`、`point`、`filter` など p5.js の組み込み関数と同じ名前の変数を宣言すると、その関数が上書きされて呼べなくなります。
- 未捕捉の例外が 1 度でも起きると描画ループが止まり、自動では復帰しません。エラーは `SLOT LOG` タブに記録されます。
- ファイルをドロップして作ったスロットでは、その `.js` ファイルの親フォルダーを基準に `loadImage()`、`loadFont()`、`loadShader()`、`loadJSON()` の相対パスが解決されます。親フォルダーの外へ出るパスや、元ファイルを持たない新規作成スロットからの相対パス読み込みは使えません。

### Three.js

Three.js 0.160.1 のコアモジュールに準拠します。`import` 文と `examples/jsm` は使えず、`THREE` は関数の第 1 引数で受け取ります。

```javascript
// @varflux threejs
// @title(EXAMPLE KNOT)
// @mode(loop)

let spin_speed = 0.6; // @range(0, 3, 0.05)
let knot;
let smoothed_rms = 0;

function setup(THREE, scene, camera, renderer, varflux) {
  renderer.setClearColor(0x000000, 1);
  let geometry = new THREE.TorusKnotGeometry(1.4, 0.38, 128, 32);
  let material = new THREE.MeshNormalMaterial();
  knot = new THREE.Mesh(geometry, material);
  scene.add(knot);
}

function draw(THREE, scene, camera, renderer, varflux) {
  smoothed_rms += (varflux.audio.rms - smoothed_rms) * 0.15;
  knot.rotation.y += 0.01 * spin_speed;
  knot.scale.setScalar(1 + smoothed_rms * 0.5);
}

function onTrigger(THREE, scene, camera, renderer, varflux) {
  knot.rotation.x += Math.PI / 2;
}
```

- `setup(THREE, scene, camera, renderer, varflux)`、`draw(THREE, scene, camera, renderer, varflux)`、`onTrigger(THREE, scene, camera, renderer, varflux)` を定義します。`setup` は `async` にも対応します。グローバルの `canvas_width`、`canvas_height`、`varflux` も参照でき、フッテージでは `varflux.input` は常に `null` です。
- ランタイムが `THREE.Scene`、初期位置 `camera.position.z = 5` の `THREE.PerspectiveCamera(75, width / height, 0.1, 1000)`、および透過対応で `pixelRatio` が `1` の `THREE.WebGLRenderer` を用意し、`draw` の直後に毎フレーム `renderer.render(scene, camera)` を実行します。
- 新しい `WebGLRenderer` の生成、`renderer.setPixelRatio` の変更、自前の `requestAnimationFrame` や `renderer.setAnimationLoop`、`window.addEventListener` の登録は行わないでください。
- `draw` の中でオフスクリーン描画のために `renderer.setRenderTarget(...)` や `renderer.autoClear = false` を使ったときは、直後の本描画がオフスクリーン先へ吸われないよう、`draw` を抜ける前に必ず `renderer.setRenderTarget(null)` と元の設定へ戻します。
- ジオメトリ、マテリアル、テクスチャは `setup` で作って再利用し、`draw` で毎フレーム作り直さないようにします。動的に差し替える `WebGLRenderTarget` や `ShaderMaterial.uniforms` 内のテクスチャは自前で `.dispose()` を呼びます。未捕捉の例外や Promise 拒否が起きると描画が止まります。
- 引数の `THREE` から既定の `LoadingManager` で作った `TextureLoader`、`CubeTextureLoader`、`FileLoader`、`ImageLoader` は、ドロップした `.js` ファイルの親フォルダー基準で相対パスを解決します。独自の `LoadingManager` や `fetch()` では解決されません。

### GLSL

シェーダー本文は GLSL 450 に準拠し、前処理のあと `naga` で WGSL へ変換されます。

```glsl
// @title(EXAMPLE RINGS)
// @mode(loop)

uniform float ring_density; // @range(4.0, 40.0, 0.5)
uniform float drift;        // @range(0.2, 3.0, 0.05)

void main() {
    vec2 uv = (gl_FragCoord.xy - 0.5 * resolution) / resolution.y;
    float wave = sin(length(uv) * ring_density - time * drift * 3.0 + audioBass * 2.0);
    float ring = smoothstep(0.0, fwidth(wave) * 1.5, wave);
    fragColor = vec4(vec3(ring), 1.0);
}
```

- ランタイムが `#version 450`、uniform ブロック、`layout(location=0) out vec4 fragColor;`、および `gl_FragColor` の別名を自動で付与します。コード内の `#version` と `precision` は自動で取り除かれます。
- `void main()` がなく `void mainImage(out vec4 fragColor, in vec2 fragCoord)` がある場合は自動で呼び出されます。Shadertoy 互換の別名として `iTime`、3 次元ではなく 2 次元ベクトルの `iResolution`、`vec2(0.5, 0.5)` 固定の `iMouse`、`iFrame` が使えます。
- `gl_FragCoord.xy` は左下原点で、`dFdx`、`dFdy`、`fwidth` も左下基準のまま動きます。`discard` した画素は前フレーム保持ではなく透明の `vec4(0.0)` になります。
- 単一パス専用のため、テクスチャ入力や履歴参照は使えません。独自 uniform は最大 128 個までの `uniform float` に限られ、組み込み名と `vf_` で始まる名前は予約されています。複数パスや画像入力が要るときは ISF ジェネレーターを使います。
- 前処理後のトークン数は 65,536 以内、括弧と添字とブロックの深さは各 64 以内、単項演算子の連鎖は 64 以内、1 文あたりの演算子は 256 以内、制御構文の深さは 63 以内、コンパイル時間は 10 秒以内です。

### ISF ジェネレーター

JSON ヘッダーとマクロは `"ISFVSN": "2"` または `"2.0"` の ISF v2 に準拠し、本文の構文と上限は GLSL と同じです。単一パスで済むときは `.frag` を優先し、複数パス、履歴バッファ、型付き UI、他レイヤーや音声テクスチャの参照が必要なときに `.fs` を使います。

- 最大 128 個までの `INPUTS` に、フィルター用の `inputImage` やトランジション用の `startImage` と `endImage` を含めないでください。別の名前で `"TYPE": "image"` を宣言すると、`SLOT` タブ上で他のレイヤーの映像を入力に選べます。自分自身のレイヤーは循環参照になるため選べません。
- `float` はスライダーになり、省略時は `MIN` が `0.0`、`MAX` が `1.0`、`DEFAULT` が `0.0` です。
- `bool` はチェックボックスになり、`DEFAULT` が必須です。
- `long` はドロップダウンになり、整数の `DEFAULT`、1 個から 1,024 個までの整数配列 `VALUES`、同数の文字列配列 `LABELS` がすべて必須です。
- `color` はスポイト付きの RGBA カラーになり、4 要素配列の `DEFAULT` が必須です。`MIN` と `MAX` を書くときは両方指定し、省くと `0.0` から `1.0` になります。
- `point2D` は 2 次元座標になり、2 要素配列の `DEFAULT` が必須です。`MIN` と `MAX` の両方を指定したときだけ MIDI やマクロから操作できます。
- `event` はトリガーボタンになり、押した直後の 1 フレームだけ `true` になる `bool` 変数として読めます。
- `audio` と `audioFFT` はそれぞれ音声波形と周波数スペクトルの 1 行テクスチャ `Rgba16Float` です。`MAX` 属性には対応していません。
- 入力名、`IMPORTED` 名、`TARGET` 名は `gl_`、`isf_`、`vf_` で始まらない識別子にし、`TIME`、`TIMEDELTA`、`FRAMEINDEX`、`PASSINDEX`、`RENDERSIZE`、`DATE` は使えません。シェーダー内ではこれらの ISF 標準変数、`isf_FragNormCoord`、`IMG_*` マクロに加えて、`bpm`、`beat`、`audioBass` などの組み込み uniform も参照できます。
- `IMPORTED` で `{ "PATH": "textures/noise.png" }` のように `.fs` ファイルの親フォルダー内の相対パス画像を読み込めます。`PASSES` は 1 個から 32 個まで指定でき、中間パスの `TARGET`、履歴を残す `PERSISTENT`、`FLOAT`、および `$WIDTH` や `$HEIGHT` とスカラー入力名を使った `WIDTH` と `HEIGHT` の式に対応します。同じフォルダーに同名の `.vs` を置くとカスタム頂点シェーダーとして連結されます。

## 仕上げの確認

- [ ] 最新のスキルへ更新したうえで仕様を確認したか
- [ ] `@title` と `@mode` を書き、Three.js では先頭 2,000 文字以内に `// @varflux threejs` を入れたか
- [ ] すべてのノブを最小値から最大値まで動かしても、0 除算、`NaN`、意図しない黒画面が起きないか
- [ ] GLSL の `min` や p5.js と Three.js の符号なし初期値で、読み込んだ直後から意図した見た目になるか
- [ ] 無音のときも映像が成立し、音が入ると滑らかに変化するか
- [ ] `oneShot` を指定した場合、再選択や再トリガーの連打で毎回先頭から再生されるか
- [ ] 下位レイヤーを透かす意図がない箇所でアルファ値が抜けておらず、目標解像度と 60 fps でフレーム落ちしないか
