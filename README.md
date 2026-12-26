<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-light.png">
  <img src="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-outline.png" width="96" alt="Philtz">
</picture>

# varflux-skills

Agent skills for authoring VarFlux effects, transitions, and footage.<br>
<sub>VarFlux 向けのカスタムエフェクト、トランジション、コードフッテージを AI エージェントで作成するためのスキル集です。</sub>

<p align="center"><a href="#en">Read more in English</a> · <a href="#ja">日本語で読む</a></p>

<a id="en"></a>

## English

<p align="center">
  <a href="https://github.com/philtzjp/varflux-skills"><img src="https://img.shields.io/github/stars/philtzjp/varflux-skills?style=social" alt="Star varflux-skills on GitHub"></a><br>
  <sub>If varflux-skills helps you, a star keeps us going.</sub>
</p>

### Quick start

1. Install the skills with the `skills` CLI.

```sh
npx -y skills add philtzjp/varflux-skills
```

To install only one skill, pass `-s` with `varflux-effect` or `varflux-footage`.

```sh
npx -y skills add philtzjp/varflux-skills -s varflux-effect
npx -y skills add philtzjp/varflux-skills -s varflux-footage
```

2. Keep installed skills up to date before authoring new effects or footage.

```sh
npx -y skills update varflux-effect -y
npx -y skills update varflux-footage -y
```

> [!TIP]
> Use `varflux-effect` when processing composed output or building slot transitions, and use `varflux-footage` when generating visuals directly inside a slot.

3. Open your coding agent and try asking:

- "Create a GLSL RGB shift effect for VarFlux with an adjustable amount knob."
- "Write an ISF wipe transition for VarFlux with a softness parameter."
- "Build a p5.js audio-reactive pulse footage sketch for VarFlux."
- "Create a Three.js 3D torus knot footage sketch that reacts to bass and retrigger events."

### Skills

<details>
<summary>varflux-effect: Custom effects and transitions</summary>
<br>

Guides AI agents through VarFlux-specific placement, input contracts, parameter extraction, and constraints for post-processing effects and slot transitions.

| Format         | Extensions       | Where it runs        | Typical use                                                   |
| -------------- | ---------------- | -------------------- | ------------------------------------------------------------- |
| GLSL           | `.frag`, `.glsl` | `MASTER`, `LAYER`    | Lightweight single-pass pixel processing                      |
| WGSL           | `.wgsl`          | `MASTER`, `LAYER`    | Direct WGSL shaders with previous-frame history access        |
| ISF Filter     | `.fs`, `.isf`    | `MASTER`, `LAYER`    | Multi-pass pipelines, persistent buffers, typed UI, audio/FFT |
| ISF Transition | `.fs`, `.isf`    | `LAYER` `Transition` | Slot-to-slot transitions driven by `progress`                 |
| Three.js       | `.js`            | `MASTER`, `LAYER`    | Projecting the input frame onto 3D meshes and scenes          |

</details>

<details>
<summary>varflux-footage: Generative code footage</summary>
<br>

Guides AI agents through real-time generative visuals placed directly into VarFlux slots, including header annotations, playback modes, knob extraction, and live state bindings.

| Format        | Extensions       | Typical use                                                     |
| ------------- | ---------------- | --------------------------------------------------------------- |
| GLSL          | `.frag`, `.glsl` | Procedural 2D patterns and raymarching                          |
| p5.js         | `.js`            | 2D graphics, typography, and stateful sketches                  |
| Three.js      | `.js`            | 3D scenes, meshes, and offscreen rendering                      |
| ISF Generator | `.fs`            | Multi-pass shaders, persistent history, audio/FFT, layer inputs |

</details>

### Specification

<details>
<summary>Included skills</summary>
<br>

| Skill             | Path                                      | Target                                                 |
| ----------------- | ----------------------------------------- | ------------------------------------------------------ |
| `varflux-effect`  | `.agents/skills/varflux-effect/SKILL.md`  | Custom effects (`MASTER`, `LAYER`) and ISF transitions |
| `varflux-footage` | `.agents/skills/varflux-footage/SKILL.md` | Slot code footage (p5.js, Three.js, GLSL, ISF)         |

</details>

<details>
<summary>Annotations and constraints</summary>
<br>

| Item            | Rule                                                                                 |
| --------------- | ------------------------------------------------------------------------------------ |
| Encoding & size | UTF-8, up to 1 MiB (`1,048,576` bytes)                                               |
| Parameter limit | Up to 128 parameters, image inputs, and event inputs combined                        |
| Display name    | `// @title(Name)` (falls back to the filename without extension)                     |
| Playback mode   | `// @mode(loop)` or `// @mode(oneShot)` for footage (defaults to `loop`)             |
| Resolution      | `// @resolution(...)` and `// @sampling(linear\|nearest)` for p5.js and Three.js     |
| Knob extraction | `// @range(min, max, step)` on `uniform float` (GLSL), `f32` fields (WGSL), or `let` |
| Three.js marker | `// @varflux threejs` within the first 2,000 characters                              |

</details>

<details>
<summary>Effect folders</summary>
<br>

VarFlux scans the top level of the OS effect folder every 200 ms.

| OS      | User folder                                      | Bundled folder                            |
| ------- | ------------------------------------------------ | ----------------------------------------- |
| macOS   | `~/Library/Application Support/VarFlux/effects/` | `VarFlux.app/Contents/Resources/effects/` |
| Windows | `%LOCALAPPDATA%\VarFlux\effects\`                | `<executable folder>\effects\`            |

</details>

### Contributing

We accept pull requests only for work a maintainer has agreed to in an [issue](https://github.com/philtzjp/varflux-skills/issues). When reporting a discrepancy between a skill and VarFlux behavior, include the VarFlux version, OS, target skill name, shader or sketch format, and the expected versus actual behavior.

Development requires Node.js 26.13.1+ and [Vite+](https://viteplus.dev/). Issues, commits, and pull requests follow [AGENTS.md](AGENTS.md). Licensed under the [MIT License](LICENSE).

```sh
vp install
vp run verify
vp test
```

<a id="ja"></a>

## 日本語

<p align="center">
  <a href="https://github.com/philtzjp/varflux-skills"><img src="https://img.shields.io/github/stars/philtzjp/varflux-skills?style=social" alt="Star varflux-skills on GitHub"></a><br>
  <sub>varflux-skills が役に立ったら、スターを付けてもらえると励みになります。</sub>
</p>

### クイックスタート

1. `skills` CLI でスキルをインストールします。

```sh
npx -y skills add philtzjp/varflux-skills
```

どちらか片方だけを入れる場合は、`-s` で `varflux-effect` か `varflux-footage` を指定します。

```sh
npx -y skills add philtzjp/varflux-skills -s varflux-effect
npx -y skills add philtzjp/varflux-skills -s varflux-footage
```

2. 新しくエフェクトやフッテージを作る前に、スキルを最新版へ更新します。

```sh
npx -y skills update varflux-effect -y
npx -y skills update varflux-footage -y
```

> [!TIP]
> 合成映像を加工するエフェクトやスロット切り替えのトランジションには `varflux-effect` を、スロットに配置して映像そのものを生成するコードには `varflux-footage` を使ってください。

3. コーディングエージェントを開き、次のように頼んでみてください。

- 「VarFlux 向けに、ズレ量をノブで調整できる GLSL の RGB シフトエフェクトを作って」
- 「VarFlux 向けに、境界のぼかし量を調整できる ISF トランジションを作って」
- 「VarFlux のスロットで動く、低音に反応する p5.js のフッテージを作って」
- 「VarFlux 向けに、音量と再トリガーに反応する Three.js のトーラスノットを作って」

### スキル

<details>
<summary>varflux-effect カスタムエフェクトとトランジション</summary>
<br>

VarFlux の合成映像を加工するカスタムエフェクトと、スロット切り替え時のトランジションを作成、修正、移植するための仕様をまとめています。配置先、入出力の契約、パラメーター抽出、制約を扱います。

| 形式               | 拡張子           | 使える場所              | 主な用途                                                   |
| ------------------ | ---------------- | ----------------------- | ---------------------------------------------------------- |
| GLSL               | `.frag`、`.glsl` | `MASTER` と `LAYER`     | 単一パスの軽量なピクセル加工                               |
| WGSL               | `.wgsl`          | `MASTER` と `LAYER`     | WGSL 直書きと前フレーム出力の参照                          |
| ISF フィルター     | `.fs`、`.isf`    | `MASTER` と `LAYER`     | マルチパス、履歴保持、型付き UI、音声や FFT の参照         |
| ISF トランジション | `.fs`、`.isf`    | `LAYER` の `Transition` | `progress` に連動するスロット切り替えの遷移演出            |
| Three.js           | `.js`            | `MASTER` と `LAYER`     | 入力映像をテクスチャとして 3D 空間やメッシュへ投影する加工 |

</details>

<details>
<summary>varflux-footage コードフッテージ</summary>
<br>

VarFlux のスロットに配置して映像そのものをリアルタイムに生成するコードフッテージの仕様をまとめています。ヘッダー注釈、再生モード、ノブ定義、テンポや音量や MIDI の参照方法を扱います。

| 形式               | 拡張子           | 主な用途                                         |
| ------------------ | ---------------- | ------------------------------------------------ |
| GLSL               | `.frag`、`.glsl` | 数式で描く 2D 表現やレイマーチング               |
| p5.js              | `.js`            | 2D 図形、タイポグラフィ、状態を持つ描画          |
| Three.js           | `.js`            | 3D シーン、メッシュ、オフスクリーン描画          |
| ISF ジェネレーター | `.fs`            | マルチパス、履歴保持、他レイヤーや音声画像の参照 |

</details>

### 仕様

<details>
<summary>収録スキル</summary>
<br>

| スキル            | パス                                      | 対象                                                            |
| ----------------- | ----------------------------------------- | --------------------------------------------------------------- |
| `varflux-effect`  | `.agents/skills/varflux-effect/SKILL.md`  | `MASTER` と `LAYER` のカスタムエフェクトと ISF トランジション   |
| `varflux-footage` | `.agents/skills/varflux-footage/SKILL.md` | p5.js、Three.js、GLSL、ISF ジェネレーターによるコードフッテージ |

</details>

<details>
<summary>注釈と共通の制約</summary>
<br>

| 項目             | 仕様                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| 文字コードと上限 | UTF-8 で保存し、サイズの上限は 1 MiB である `1,048,576` バイトです                                        |
| 入力数の上限     | パラメーター、追加画像、イベント入力の合計は 128 個以内に収めます                                         |
| 表示名           | `// @title(表示名)` で指定します。省くと拡張子を除いたファイル名になります                                |
| 再生モード       | フッテージでは `// @mode(loop)` か `// @mode(oneShot)` を指定します。既定は `loop` です                   |
| 解像度と補間     | p5.js と Three.js のフッテージでは `// @resolution(...)` と `// @sampling(linear\|nearest)` が使えます    |
| ノブ抽出         | GLSL の `uniform float`、WGSL の `f32` フィールド、JS の `let` 宣言に `@range(min, max, step)` を付けます |
| Three.js 判定    | 先頭 2,000 文字以内に `// @varflux threejs` を書きます                                                    |

</details>

<details>
<summary>エフェクトフォルダー</summary>
<br>

VarFlux は 200 ミリ秒ごとに OS ごとのエフェクトフォルダー直下を走査します。

| OS      | ユーザー用フォルダー                             | アプリ同梱フォルダー                      |
| ------- | ------------------------------------------------ | ----------------------------------------- |
| macOS   | `~/Library/Application Support/VarFlux/effects/` | `VarFlux.app/Contents/Resources/effects/` |
| Windows | `%LOCALAPPDATA%\VarFlux\effects\`                | `<実行ファイルと同じフォルダー>\effects\` |

</details>

### コントリビューション

PR は、[Issue](https://github.com/philtzjp/varflux-skills/issues) でメンテナーが合意した作業だけ受け付けます。スキルの記述と VarFlux 本体の挙動に食い違いを見つけた場合は、VarFlux のバージョン、OS、対象のスキル名、対象形式、期待した挙動と実際の挙動を書いて報告してください。

開発には Node.js 26.13.1 以上と [Vite+](https://viteplus.dev/) が必要です。Issue、コミット、PR の書き方は [AGENTS.md](AGENTS.md) に従います。ライセンスは [MIT License](LICENSE) です。

```sh
vp install
vp run verify
vp test
```
