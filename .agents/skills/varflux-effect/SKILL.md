---
name: varflux-effect
description: VarFlux のカスタムエフェクトとカスタムトランジションを作成、修正、移植するときに使う。GLSL、WGSL、ISF フィルター、ISF トランジション、Three.js エフェクトを対象とする。スロットに配置して映像そのものを生成するコードを作る場合は varflux-footage スキルを使う。
---

# varflux-effect

VarFlux で合成映像を加工するカスタムエフェクトと、スロット切り替えを演出するカスタムトランジションの仕様を定めます。GLSL、WGSL、ISF、Three.js の言語構文や標準 API はそれぞれの公式仕様に従い、ここでは VarFlux 固有の配置先、入出力、制約だけを説明します。スロットに入れて映像を生成するコードを作る場合は `varflux-footage` スキルを使ってください。

## 最新版の確認

作業を始める前に、このスキルに更新がないかを必ず確認します。

```sh
npx -y skills update varflux-effect -y
```

上のコマンドで最新版へ更新してから、このファイルを最後まで読み直してください。過去の会話やメモリに残った古い仕様には従わず、更新後の記述を優先します。スキルの内容をメモリに保存しないでください。

## エフェクトを使う場所と配置先

VarFlux は、複数のレイヤーに並べたスロットの映像をリアルタイムに合成して `OUT` へ出力する VJ アプリケーションです。本番中の映像を止めないため、カスタムエフェクトがコンパイル中やエラーになったときも画面は黒くならず、直前に成功していたシェーダーを保つか入力映像をそのまま通して、エフェクトカード上に理由を表示します。

カスタムエフェクトは次の 3 か所で使えます。なお、スロット個別の `FILTER` 欄は組み込みのカラーキーとルミナンスキー専用であり、カスタムエフェクトは追加できません。

- 画面下段の `MASTER EFFECTS` では、全レイヤーを合成した最終映像に対して左から右へ順番にエフェクトを掛けます。左下の `EFFECT BROWSER` のカードをクリックすると末尾へ追加されます。
- 右パネル `LAYER` タブの `Effects` では、選択中のレイヤー 1 つだけの映像に対して上から下へ順番にエフェクトを掛けます。末尾の `+` ボタンから追加します。
- 右パネル `LAYER` タブの `Transition` では、同じレイヤー内で別スロットへ切り替えるときの遷移演出を指定します。`Type` で `ISF` を選ぶと、ISF トランジション形式のカスタムエフェクトを選べます。

エフェクトカード上のパラメーターは、マウス操作に加えて、`MIDI` タブの `Learn` による CC や Note の割り当て、`MACRO` タブのマクロノブや LFO による変調に対応しています。

ファイルは任意の場所からドロップするのではなく、OS ごとのエフェクトフォルダー直下に置きます。VarFlux は 200 ミリ秒ごとにこのフォルダーを走査し、一覧を更新します。

| OS      | ユーザー用フォルダー                             | アプリ同梱フォルダー                      |
| ------- | ------------------------------------------------ | ----------------------------------------- |
| macOS   | `~/Library/Application Support/VarFlux/effects/` | `VarFlux.app/Contents/Resources/effects/` |
| Windows | `%LOCALAPPDATA%\VarFlux\effects\`                | `<実行ファイルと同じフォルダー>\effects\` |

- 走査対象はエフェクトフォルダー直下のファイルだけです。サブフォルダー内のエフェクトは一覧に出ませんが、ISF の `IMPORTED` 画像や Three.js のテクスチャ素材をサブフォルダーに置くことはできます。エフェクトフォルダー自体をシンボリックリンクやジャンクションで別パスへ向けることは拒否されます。
- エフェクトを追加するとソースコードがプロジェクトに埋め込まれるため、元ファイルがない環境でも保存済みプロジェクトを再生できます。元ファイルへのアクセスが許可されている間は外部エディターでの保存が自動で同期されます。`SETTINGS` の `Auto-run` が有効なら保存と同時に反映され、無効ならカードの `RUN` を押した時点で反映されます。

## 対応形式と共通ルール

ソースファイルは UTF-8 で保存し、サイズの上限は 1 MiB である 1,048,576 バイトです。パラメーター、追加画像、イベント入力の合計は 128 個以内に収めます。`// @title(表示名)` を書くとブラウザとカードの表示名を指定でき、省くと拡張子を除いたファイル名になります。ISF 形式ではファイルの先頭を必ず `/*{ ... }*/` にし、`// @title(...)` はその直後に書きます。

| 形式               | 拡張子                 | 判定条件                                                          | 使える場所              | 主な用途                                                   |
| ------------------ | ---------------------- | ----------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------- |
| GLSL               | `.frag` または `.glsl` | ISF ヘッダーを持たない                                            | `MASTER` と `LAYER`     | 単一パスの軽量なピクセル加工                               |
| WGSL               | `.wgsl`                | 拡張子が `.wgsl`                                                  | `MASTER` と `LAYER`     | WGSL 直書き、単一パスでの前フレーム出力の参照              |
| ISF フィルター     | `.fs` または `.isf`    | `INPUTS` に `inputImage` を持つ ISF v2                            | `MASTER` と `LAYER`     | マルチパス、履歴保持、色や選択肢などの UI、他レイヤー参照  |
| ISF トランジション | `.fs` または `.isf`    | `INPUTS` に `startImage`、`endImage`、`progress` を持つ ISF v2    | `LAYER` の `Transition` | スロット切り替え時の遷移演出                               |
| Three.js           | `.js`                  | `// @varflux threejs` または `setup(THREE` か `draw(THREE` を含む | `MASTER` と `LAYER`     | 入力映像をテクスチャとして 3D 空間やメッシュへ投影する加工 |

ISF ヘッダー付きの `.frag` や `.glsl` も ISF フィルターとして扱われます。

### 予約名と組み込み値

- `vf_` で始まる名前と、`time`、`resolution`、`mouse`、`frame`、`beat`、`bpm`、`audioLevel`、`audioRms`、`audioBass`、`audioMid`、`audioTreble`、`triggerCount`、`inputImage` は予約されており、パラメーター名には使えません。ISF ではさらに `gl_` と `isf_` で始まる名前、および `TIME`、`TIMEDELTA`、`FRAMEINDEX`、`PASSINDEX`、`RENDERSIZE`、`DATE` も予約されています。
- GLSL、WGSL、ISF のエフェクトで毎フレーム更新される組み込み値は、経過秒数の `time`、描画幅と高さの `resolution`、フレーム番号の `frame` に加え、ISF 標準変数とトランジションの `progress` です。`bpm`、`beat`、`audioRms`、`audioBass` などのフッテージ用変数は名前だけ予約されており、エフェクトでは `0` のまま更新されません。エフェクトを音や拍に連動させるときは、ISF の `audio` や `audioFFT` 入力、Three.js の `varflux` オブジェクト、またはパラメーターへの MIDI と LFO の割り当てを使います。

## 形式ごとの仕様

### GLSL

シェーダー本文は GLSL 450 に準拠し、前処理のあと `naga` で WGSL へ変換されます。

```glsl
// @title(RGB SHIFT)

uniform float amount; // @range(0.0, 0.05, 0.001)

void main() {
    vec2 uv = gl_FragCoord.xy / resolution;
    vec4 base = sampleInput(uv);
    float r = sampleInput(uv + vec2(amount, 0.0)).r;
    float b = sampleInput(uv - vec2(amount, 0.0)).b;
    fragColor = vec4(r, base.g, b, base.a);
}
```

- ランタイムが `#version 450`、uniform ブロック、`out vec4 fragColor;`、別名の `gl_FragColor`、線形サンプラー `inputImage`、および `vec4 sampleInput(vec2 uv)` を自動で付与します。コード内の `#version` と `precision` は自動で取り除かれます。
- `gl_FragCoord.xy` は左下原点です。入力テクスチャは左上原点で格納されていますが、`vec2 uv = gl_FragCoord.xy / resolution;` を `sampleInput(uv)` に渡せば上下反転を意識せず正しい向きで取得できます。`texture(inputImage, ...)` を直接呼ぶ場合だけ `vec2(uv.x, 1.0 - uv.y)` の反転が必要です。
- `void main()` がなく `void mainImage(out vec4 fragColor, in vec2 fragCoord)` がある場合は自動で呼び出されます。Shadertoy 互換の別名として `iTime`、2 次元ベクトルの `iResolution`、`iFrame` も使えます。
- ノブは単独の `uniform float <name>;` と同じ行か直前の `//` 行に `@range(min, max, step)` を書いて定義します。`step` を省くと `0.01` になります。読み込み時の初期値は `min` になり、`@range` のない `uniform float` は `0.0` のままです。追加テクスチャや複数パスは使えません。
- 前処理後のトークン数は 65,536 以内、括弧と添字とブロックの深さは各 64 以内、単項演算子の連鎖は 64 以内、1 文あたりの演算子は 256 以内、制御構文の深さは 63 以内、コンパイル時間は 10 秒以内です。

### WGSL

シェーダー構文とアライメント規則は WGSL の公式仕様に準拠します。前置きラッパーは付かず、書いたコードがそのままコンパイルされます。

```wgsl
// @title(THRESHOLD FEEDBACK)

struct Params {
    resolution: vec2<f32>,
    threshold: f32, // @range(0.0, 1.0, 0.01)
    _pad0: f32,
}

@group(0) @binding(0) var<uniform> params: Params;
@group(1) @binding(0) var source_texture: texture_2d<f32>;
@group(1) @binding(1) var source_sampler: sampler;
@group(1) @binding(2) var history_texture: texture_2d<f32>;

@fragment
fn main(@location(0) uv: vec2<f32>) -> @location(0) vec4<f32> {
    let current = textureSample(source_texture, source_sampler, uv);
    let previous = textureSample(history_texture, source_sampler, uv);
    let diff = length(current.rgb - previous.rgb);
    return select(previous, current, diff < params.threshold);
}
```

- エントリーポイントは `@fragment fn main` の 1 つだけです。頂点シェーダーから左上原点で `0.0` から `1.0` の `@location(0) uv: vec2<f32>` と `@builtin(position) pos: vec4<f32>` を受け取れます。上下反転パスを通らないため、`textureSample(source_texture, source_sampler, uv)` をそのまま返すと入力と同じ向きになります。
- `@group(0) @binding(0) var<uniform> params: Params;` は必須です。組み込みフィールドとして `resolution: vec2<f32>`、`time: f32`、`frame: i32` を含められます。ノブにするフィールドは `name: f32,` で宣言して同じ行か直前の `//` 行に `@range(min, max, step)` を付け、初期値は `min` になります。WGSL の uniform アライメントに合わせて、`vf_` で始まらない `_pad0: f32,` などのパディングを入れて構造体サイズを揃えます。
- `@group(1) @binding(0)` に直前の入力映像 `texture_2d<f32>`、`@group(1) @binding(1)` に線形フィルタの `sampler` が渡されます。`@group(1) @binding(2)` を宣言すると、前フレームでのこのエフェクト自身の出力 `texture_2d<f32>` が自動で渡されます。

### ISF フィルター

JSON ヘッダーとマクロは `"ISFVSN": "2"` または `"2.0"` の ISF v2 に準拠し、本文の構文と上限は GLSL と同じです。

```glsl
/*{
    "ISFVSN": "2",
    "INPUTS": [
        { "NAME": "inputImage", "TYPE": "image" },
        { "NAME": "tint", "LABEL": "Tint", "TYPE": "color", "DEFAULT": [1.0, 0.8, 0.5, 1.0] },
        { "NAME": "mix_amount", "LABEL": "Mix", "TYPE": "float", "MIN": 0.0, "MAX": 1.0, "DEFAULT": 0.5 }
    ]
}*/
// @title(COLOR TINT)

void main() {
    vec4 src = IMG_THIS_NORM_PIXEL(inputImage);
    vec3 tinted = src.rgb * tint.rgb;
    gl_FragColor = vec4(mix(src.rgb, tinted, mix_amount), src.a);
}
```

- `INPUTS` には `{ "NAME": "inputImage", "TYPE": "image" }` がちょうど 1 つ必要です。別の名前で `"TYPE": "image"` を追加すると、カードのドロップダウンから同じ入力映像か任意のレイヤー映像を選んで合成できます。レイヤーエフェクトで自分自身のレイヤーを選ぶと循環参照になるため無効化されます。
- `float` はスライダーになり、省略時は `MIN` が `0.0`、`MAX` が `1.0`、`DEFAULT` が `0.0` です。
- `bool` はチェックボックスになり、`DEFAULT` が必須です。
- `long` はドロップダウンになり、整数の `DEFAULT`、1 個から 1,024 個までの整数配列 `VALUES`、同数の文字列配列 `LABELS` がすべて必須です。
- `color` はスポイト付きの RGBA カラーになり、4 要素配列の `DEFAULT` が必須です。`MIN` と `MAX` を書くときは両方指定し、省くと `0.0` から `1.0` になります。
- `point2D` は 2 次元座標になり、2 要素配列の `DEFAULT` が必須です。`MIN` と `MAX` の両方を指定したときだけ MIDI やマクロから操作できます。
- `event` はトリガーボタンになり、押した直後の 1 フレームだけ `true` になる `bool` 変数として読めます。MIDI Note の割り当てにも対応します。
- `audio` と `audioFFT` はそれぞれ音声波形と周波数スペクトルの 1 行テクスチャ `Rgba16Float` を受け取ります。`MAX` 属性には対応していません。
- 画像の取得には `IMG_THIS_NORM_PIXEL`、`IMG_NORM_PIXEL`、`IMG_PIXEL`、`IMG_THIS_PIXEL`、`IMG_SIZE`、`_<name>_imgRect` を使います。入力画像と中間 `TARGET` の向きの差はランタイムが自動で補正します。
- `IMPORTED` で `{ "PATH": "lut.png" }` のようにエフェクトフォルダー内の相対パス画像を読み込めます。`PASSES` は 1 個から 32 個まで指定でき、`TARGET`、`PERSISTENT`、`FLOAT`、`WIDTH`、`HEIGHT` の式に対応します。同じフォルダーに同名の `.vs` を置くとカスタム頂点シェーダーとして連結されます。

### ISF トランジション

スロット切り替え時の遷移専用エフェクトです。基本仕様は ISF フィルターと共通で、次の入力契約を持ちます。

```glsl
/*{
    "ISFVSN": "2",
    "INPUTS": [
        { "NAME": "startImage", "TYPE": "image" },
        { "NAME": "endImage", "TYPE": "image" },
        { "NAME": "progress", "TYPE": "float", "MIN": 0.0, "MAX": 1.0 },
        { "NAME": "softness", "LABEL": "Softness", "TYPE": "float", "MIN": 0.01, "MAX": 0.5, "DEFAULT": 0.1 }
    ]
}*/
// @title(WIPE X)

void main() {
    vec2 uv = isf_FragNormCoord;
    vec4 from_color = IMG_NORM_PIXEL(startImage, uv);
    vec4 to_color = IMG_NORM_PIXEL(endImage, uv);
    float edge = mix(-softness, 1.0 + softness, progress);
    float mask = smoothstep(edge - softness, edge + softness, uv.x);
    gl_FragColor = mix(to_color, from_color, mask);
}
```

- `INPUTS` に切り替え元の `startImage`、切り替え先の `endImage`、および `MIN: 0.0` と `MAX: 1.0` を持つ `progress` の 3 つが必須です。`progress` はレイヤーの `Duration` と `Easing` に従ってホストが毎フレーム供給します。`progress` が `0.0` のとき `startImage`、`1.0` のとき `endImage` と一致するように書きます。
- `EFFECT BROWSER` には出ず、`LAYER` タブの `Transition` で `Type` を `ISF` にしたときの一覧にだけ出ます。追加パラメーター、他レイヤーを参照する `image` 入力、`PASSES`、同名の `.vs` を使えます。
- トランジションでは `event`、`audio`、`audioFFT`、および `IMPORTED` は使えません。

### Three.js

Three.js 0.160.1 のコアモジュールに準拠します。`examples/jsm` と `import` 文は使えません。先頭 2,000 文字以内に必ず `// @varflux threejs` を書きます。

```javascript
// @varflux threejs
// @title(TILT PANEL)

let tilt_angle = 0.35; // @range(0, 1.2, 0.01)
let panel;

function setup(THREE, scene, camera, renderer, varflux) {
  renderer.setClearColor(0x000000, 0);
  varflux.input.colorSpace = THREE.SRGBColorSpace;
  let aspect = canvas_width / canvas_height;
  let geometry = new THREE.PlaneGeometry(3.2 * aspect, 3.2, 1, 1);
  let material = new THREE.MeshBasicMaterial({
    map: varflux.input,
    transparent: true,
    side: THREE.DoubleSide,
  });
  panel = new THREE.Mesh(geometry, material);
  scene.add(panel);
  camera.position.z = 4;
}

function draw(THREE, scene, camera, renderer, varflux) {
  panel.rotation.y = Math.sin(performance.now() * 0.001) * tilt_angle;
}
```

- 第 5 引数 `varflux` にある `varflux.input` が、直前の合成映像を持つ `THREE.DataTexture` です。`flipY` は `true` で、UV は通常の Three.js テクスチャと同じ左下原点です。
- `renderer` は sRGB 出力が有効な一方、`varflux.input` は `THREE.NoColorSpace` で作られます。`MeshBasicMaterial` などの組み込みマテリアルに渡すときは、色変換の二重適用で白浮きしないよう `setup` で `varflux.input.colorSpace = THREE.SRGBColorSpace` を設定します。色空間変換を含まない独自の `ShaderMaterial` でそのまま出力する場合は `NoColorSpace` のままで元の色と一致します。
- `varflux.input` はエフェクトが有効なあいだ同じインスタンスが保たれ、毎フレーム内部の画素とサイズだけが更新されます。`setup` で一度だけマテリアルや `uniforms` に渡し、ホスト管理の共有テクスチャなので `varflux.input.dispose()` は呼ばないでください。
- 新しい `WebGLRenderer` の生成、`renderer.setPixelRatio` の変更、自前の `requestAnimationFrame` や `setAnimationLoop`、`window.addEventListener` の登録は行わないでください。`draw` の中で `WebGLRenderTarget` を使ったときは、末尾で必ず `renderer.setRenderTarget(null)` に戻します。ブラウザプロセスを経由するため出力は約 3 フレーム遅れるので、2D で済む加工には GLSL、WGSL、ISF を優先します。
- `varflux.transport`、`varflux.audio`、`varflux.midi`、`varflux.project` を読み取り専用で参照できます。ノブは符号なしの数値リテラルで初期化した `let` 宣言に `@range(min, max, step)` を付けて定義します。`const`、`var`、負数リテラル、計算式からは抽出されません。
- 引数の `THREE` から作った既定のローダーで相対パスを使う場合、エフェクトフォルダー配下のファイルだけを読み取れます。

## 仕上げの確認

- [ ] 最新のスキルへ更新したうえで仕様を確認したか
- [ ] エフェクトフォルダー直下に置き、`@title` を付けたか。Three.js では `// @varflux threejs` を先頭付近に書いたか
- [ ] すべてのパラメーターを最小値から最大値まで動かしても、意図しない黒画面や `NaN` が起きないか
- [ ] レイヤーエフェクトで使うときに不要なアルファ値の破壊がなく、背景の透過が保たれるか
- [ ] 映像の上下左右が反転していないか。GLSL は `sampleInput(uv)`、WGSL はそのまま `uv`、ISF は `IMG_*` マクロ、Three.js は `varflux.input` を使っているか
- [ ] ISF トランジションでは `progress` が `0.0` で `startImage`、`1.0` で `endImage` と一致し、切り替え前後で映像が飛ばないか
- [ ] 目標解像度と 60 fps でフレーム落ちせずに動作するか
