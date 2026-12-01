# MMD Tools for Maya (v1.0.6)

<p align="center">
  <img src="image/overview_v1.0.5_01.png" alt="MMD Viewport Renderer" width="80%"><br>
  <sub>ビューポート画面 - MMD特有のエッジを表現するレンダラー (v1.0.5)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.5_02.png" alt="MMD Renderer" width="80%"><br>
  <sub>レンダリング画面 - MMD特有のエッジを表現するレンダラー (v1.0.5)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.4_05.png" alt="モデルインポート (ボーン・剛体・Joint表示)" width="80%"><br>
  <sub>ビューポート画面 - モデルインポート[ボーン・剛体・Joint表示] (v1.0.4)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.4_03.png" alt="モデルインポート (ボーン・剛体・Joint非表示)" width="80%"><br>
  <sub>ビューポート画面 - モデルインポート[ボーン・剛体・Joint非表示] (v1.0.4)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.4_06.png" alt="リアルタイムレンダリングベイク" width="80%"><br>
  <sub>物理演算ベイクGUI - テクスチャ対応 (v1.0.4)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.4_04.png" alt="表情操作モーフ" width="80%"><br>
  <sub>表情操作（モーフ） - レミリアとフランの帽子off (v1.0.4)</sub>
</p>

<p align="center">
  <img src="image/overview_v1.0.4_02.png" alt="複数のモデルをインポート" width="80%"><br>
  <sub>複数モデルのインポート画面 - ドラッグ&ドロップ対応 (v1.0.4)</sub>
</p>

Autodesk Maya 上で MMD（PMX形式推奨、非推奨: PMD / DirectX .x）モデルやアクセサリのインポート、VMDモーション・カメラ・音声のインポート、モデル構造の一括解析・辞書登録、表情操作（モーフ）、およびリアルタイムレンダリングベイク対応の物理演算を行うための Maya 用プラグインです。

> [!CAUTION]
> 使用するモデル・モーションの利用規約をしっかりと確認し、主に**MMDやMMM以外のソフトウェア**での使用が禁止されている場合は使用しないでください。

> [!WARNING]
> **【DirectX .x 形式の非推奨について】**: DirectX (.x) 形式のインポート機能は現在**非推奨**となっています。
> 新しいアップデートにて、PMD形式でインポートした場合、PMXに変換する機能を実装しました。
> まだPMX変換機能は試験的でモデルによっては正常に変換できない場合があるかもしれません。
> その場合、事前に「PMXエディタ」等でPMX形式に保存・変換してから読み込んでください。

---

## 主な特徴

| カテゴリ                 | 機能                        | 概要                                                                                                                                                                       |
| :----------------------- | :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **モデルインポート**     | PMX / PMD / .x 読み込み     | メッシュ、ボーン、ウェイト、テクスチャ、表情モーフを自動展開（PMX推奨、PMD/.xは非推奨）                                                                                    |
| **質感・シェーディング** | MMD専用シェーダー           | トゥーン影、スフィアマップ、輪郭線を再現し、Maya上での白飛びや暗さを解消                                                                                                   |
| **アニメーション**       | VMDモーション・音源取り込み | キャラクターダンス、カメラ、照明、音源（WAV）をキーフレーム展開し即座に再生可能                                                                                            |
| **物理演算ベイク**       | 3つの物理エンジン対応       | 外部描画連携のリアルタイムベイク、本家準拠のBullet、高速・安定のXPBDから選択可能                                                                                           |
| **文字コード・堅牢性**   | 辞書登録・自動リネーム      | 特殊文字・中国語モデルの文字化けを防止し、未登録漢字の対話型辞書登録をサポート                                                                                             |
| **モデル・エディタ**     | MMD Model Editor            | PMXエディタ準拠の8タブ構成（情報・頂点・面・材質・ボーン・モーフ・剛体・Joint）。2カラムUIにより、材質・ボーン・モーフ等の属性編集やシーン同期、後付けボーン作成をサポート |
| **解析ツール**           | モデル情報解析              | PMX内部の材質・剛体・ジョイント情報をワンクリックで確認・テキスト出力                                                                                                      |

### 対応スキニング方式（PMXウェイト変形方式）

MMD（PMX 2.0 / PMX 2.1）で定義されている各種スキニング方式に対応しており、Mayaの `skinCluster` へ適切にマッピングしてインポートします。

| スキニング方式 | 概要                             | Mayaインポート時の変換・バインド挙動                                                                                  | 備考・活用方法                                                                                                                                    |
| :------------- | :------------------------------- | :-------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **BDEF1**      | 1ボーン剛体変形                  | 対象ボーンにウェイト `1.0` を直接割り当てます。                                                                       | アクセサリーや装飾品、剛体結合パーツ等で利用されます。                                                                                            |
| **BDEF2**      | 2ボーン線形補間                  | 2本のボーンに対して指定比率（`w0` および `1.0 - w0`）で線形ウェイトを割り当てます。                                   | 一般的な関節部（肘・膝など）で広く使われる標準的な方式です。                                                                                      |
| **BDEF4**      | 4ボーン線形補間                  | 最大4本の影響ボーン（`maximumInfluences=4`）に正規化された各ウェイトを忠実に割り当てます。                            | 複雑な衣装や肩周りなどの滑らかな変形を実現します。                                                                                                |
| **SDEF**       | 球面変形 (Spherical Deform)      | MMD特有の変形比率ウェイトを抽出し、2ボーンのリニアブレンドウェイトとしてMayaの `skinCluster` へ高精度に割り当てます。 | Maya標準にはないMMD独自の球面変形パラメータを、Maya上で破綻なく動くように確実なマッピングを行います。                                             |
| **QDEF**       | デュアルクォータニオン (PMX 2.1) | 4本のボーンとウェイト配列を解析・正規化し、Mayaのスキンクラスターへ展開します。                                       | Mayaの `skinCluster` で `Skinning Method` を「Dual Quaternion」に切り替えることで、QDEF特有の関節の体積維持（ボリューム保持）効果を発揮できます。 |

> [!NOTE]
> ウェイトの合計が `0` の頂点や破損データによる `NaN`（非数）が含まれる頂点に対しても確実なフォールバック処理を備えており、スキニングエラーによるインポート停止を防ぐ堅牢な保護設計となっています。

### 物理演算ベイク方式の比較

| 方式                                                         | 実行環境 / 連携                                                  | 特徴とメリット                                                                                                                                                                              | 推奨用途                                                                                                                             |
| :----------------------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **物理演算ベイクソフトウェア**<br>(リアルタイムレンダリング) | 外部ソフトウェア<br>(C# / BulletSharp / ハードウェアベイク(GPU)) | 独立ウィンドウで物理挙動を描画しながら高速シミュレーションを行い、結果をMayaへ直接送信・ベイク。Mayaの描画負荷の影響を受けない。ハードウェアベイク(GPU)により頂点スキニングをCUDA並列化可能 | 長髪や多重スカートなどの重い揺れもの、挙動を目視確認しながらきれいで自然な物理演算でベイクしたい場合。こちらの使用をおすすめします。 |
| **Bullet物理 (GUI無し)**                                     | Maya内蔵<br>(C++ mmd_bullet_275.dll / mmd_bullet_283.dll)        | MMD本家採用の「Bullet 2.75（挙動再現重視）」および改良版「Bullet 2.83.7（安定性重視）」の両方を搭載。GUIから自由に切り替えて高速にシミュレーション。                                        | MMD本家と同一の物理挙動をMaya単体で高速にテスト・ベイクしたい場合                                                                    |
| **XPBD物理 (GUI無し)**                                       | Maya内蔵<br>(C++ mmd_xpbd.dll)                                   | 拡張位置ベース動力学（XPBD）によるシミュレーション。（※現在挙動が不安定なため非推奨）                                                                                                       | 使用をおすすめしません。                                                                                                             |

---

## 動作要件と開発環境

- **Maya 2025**: 動作確認済み、推奨 (2024から2027まで`mll`をビルドしましたが未検証です)
- **Python**: 3.11.4
- **OS**: Windows 11 (x64)
- **MikuMikuDance**: 9.32 (x64)

---

## インストール手順

Maya の標準プラグインディレクトリ（`plug-ins`）に配置してロードします。plug-insフォルダが無い場合は作成してください。
以下のファイルの配置構造を参考に設置します。

### ファイルの配置構造

Maya のプラグインフォルダに、以下の構造のままフォルダごと配置してください：

```text
C:\Users\<ユーザー名>\Documents\maya\plug-ins\
├── mmd_tools_for_maya_plugin.py      # 【必須】Maya用プラグインローダー (Mayaが最初に読み込むファイル)
└── mmd_tools_for_maya/               # 【必須】ツール本体のフォルダ
    ├── __init__.py                   # 初期化スクリプト
    ├── ui/                           # 操作画面 (モダン統合GUI・表情操作パネル・プラグイン管理)
    ├── ui_editor/                    # MMD Model Editor 独立設定画面 (材質管理・モデル設定)
    ├── ui_other_importer/            # その他モデルインポーター画面 (VRMインポート・一括削除)
    ├── other_converters/             # 外部モデル解析・構築スクリプト (VRM 0.x / 1.0)
    ├── maya_converters/              # Maya ↔ MMD 相互変換スクリプト (PMX/PMD/VMD/PMD2PMX・エッジベイク)
    ├── pmx_analyzer/                 # モデル構造の解析・一括保存・ユーザー辞書登録
    ├── mmd_parser/                   # MMDバイナリ・テキスト構文解析パーサー (PMX/PMD/VMD/VPD/X)
    ├── physics/                      # 物理演算統合モジュール
    │   ├── bullet_engine/            # 本家MMD再現 Bullet物理演算モジュール (zlib)
    │   │   └── bin/                  # 【Bullet 2.75 / 2.83.7 物理エンジンDLL】
    │   ├── cpp_engine/               # 自作 XPBD 物理演算モジュール (MIT)
    │   │   └── bin/mmd_xpbd.dll      # 【XPBD物理エンジンDLL】
    │   ├── physics_bake_cs/          # MMD物理演算リアルタイムベイクアプリ (CPU)
    │   │   └── bin/Release/          # 【ベイク実行本体 (PhysicsSimulationBakeViewer_275.exe 等)】
    │   ├── physics_bake_gpu_cs/      # MMD物理演算リアルタイムベイクアプリ (ハードウェアベイク(GPU))
    │   │   └── bin/Release/          # 【ベイク実行本体 (PhysicsSimulationBakeViewerGpu.exe)】
    │   └── physics_bridge_cs/        # MMD物理演算シミュレーションビューア
    │       └── bin/Release/          # 【ビューア実行本体 (MmdPhysicsBridge.exe)】
    ├── plugins/                      # C++ プラグイン統合モジュール
    │   ├── mmd_material_plugin/      # MMD統合マテリアル & レンダーオーバーライドプラグイン
    │   │   └── bin/                  # 【プラグイン本体 (mmd_material.mll)】
    │   │                             # ※mmdMaterial / mmdToonShader / MMD Viewport Renderer / mmdRender を内包
    │   ├── mmd_fast_plugin/          # 高速インポート＆モーション・ベイク統合プラグイン
    │   │   └── bin/                  # 【プラグイン本体 (mmd_fast.mll)】
    │   └── mmd_motion_plugin/        # 旧高速モーション処理プラグイン (mmd_fast_pluginに統合済み)
    │       └── bin/                  # 【旧プラグイン本体 (mmd_motion.mll)】
    ├── asset/                        # ユーザー辞書・マッピングデータ格納フォルダ
    ├── toon/                         # 標準トゥーン影テクスチャ
    └── docs/                         # 詳細技術仕様書
```

### Maya でのロード手順（ツール本体の起動）

- Maya を起動します。
- 上部メニューから **ウィンドウ (Windows) > 設定/プリファレンス (Settings/Preferences) > プラグイン マネージャ (Plug-in Manager)** を開きます。
- プラグイン一覧の中から **`mmd_tools_for_maya_plugin.py`** を探します。
- **ロード (Loaded)** および **自動ロード (Auto load)** のチェックボックスをオンにします。
- Maya メインメニューバーの右端に **[MMD]** メニューが追加され、**MMD Tools for Maya** をクリックするとツールウィンドウが起動します。

### プラグイン関連の確認方法

本ツールでは複数の `.dll` や `.mll` を使用しています。主にMMDシェーダーや高速化などに使用しています。

<p align="center">
  <img src="image/overview_v1.0.5_03.png" alt="プラグイン管理" width="50%"><br>
  <sub>プラグイン管理タブ[画像のようになっていればOK] (v1.0.5)</sub>
</p>

- **自動ロード（通常はこちら）**:
  - プラグインを有効にすると自動的にmll(C++でコンパイルしたプラグイン)は有効になります。特別な操作は必要ありません。
  - 正しく読み込まれているかは、画像を参考に「プラグイン管理」のステータス欄に **[● プラグイン読み込み済み]** と緑色で表示されていることで確認できます。
  - もし **[○ プラグイン未読み込み]** となっている場合は、下にある **[すべてのプラグインを一括再読み込み]** ボタンを1クリックするだけで読み込まれます。

- モデルが緑色になってしまっている場合、プラグインは読み込まれていないので、**[すべてのプラグインを一括再読み込み]** と **[すべてのプラグインの自動ロードを設定]** を押して、再度シーンやモデルを読み込んでください。

- **手動で適用・解除・確認する場合**:
  - Maya 上部メニュー **ウィンドウ > 設定/プリファレンス > プラグイン マネージャ** を開きます。
  - リスト上部の検索欄で **「mmd」と検索すると `mmd_*.mll`** を確認できます。

> [!WARNING]
> **【MMD Viewport RendererとMMD Rendererについて】**: 現在ベータ版の機能です。
> 複数の修正が予定されています。
> 主に、ステージモデルなど広いモデルやスカイドームなどはエッジの線に背景が描画されて白くなってしまっています。
> また、一部の透過素材に対応していません。その場合Maya標準の「Viewport 2.0」をご利用ください。

---

## 技術仕様書 (Technical Specifications)

本ツールの内部アーキテクチャや、モデルのインポートから物理演算ベイクに至る一連の仕組み・図解・各詳細ドキュメントへのご案内については、以下の技術仕様書をご覧ください：

- [**MMD Tools for Maya 技術仕様書 (インポートから物理演算ベイクまでの仕組み解説)**](docs/technical_overview_guide.md)

---

## 今回のアップデート内容 (v1.0.6)

---

## 今後の開発ロードマップ (Roadmap - v1.0.7 予定)

次期バージョン（**v1.0.7**）では、以下の内容や修正を予定しています：

以下検討中の内容：

- **剛体の物理演算の最適化**
- **GUI操作性のブラッシュアップ**
- **その後気づいた不具合などを修正**
- **MMD Model Editorやその他モデルインポートの機能拡張**
- **ステージモデルなどでのエッジ輪郭線描画の修正**

---

## 前回のアップデート内容 (v1.0.6)

- **MMD Viewport Renderer & MMD Rendererで透過素材が黒くなるまたは消える問題の修正**
- **VPDが正しくインポートできない問題の修正**
- **スカイドームやステージモデルはインポート後、ボーンを非表示**
- **ライト作成後、Showでライトの表示をオフにする機能を追加**
- **その他モデルインポートを実装 (試験的機能)**
  - **現状VRMモデルのみ対応 (ベータ版)**
- **標準辞書、個人辞書の最適化**
- **ファイルパスが正しく保持されない問題を修正**
- **物理演算ベイクGUIにハードウェアベイクを追加**
- **物理演算関連フォルダを `physics/` 配下へ統合集約**
- **プラグイン関連フォルダを `plugins/` 配下へ統合集約**
- **フォルダ名称の明確化（`converters` → `maya_converters`、`mmd_core` → `mmd_parser`）**
- **MMD Model Editorの作成 (試験的機能)**
- **GUI操作性のブラッシュアップ**
- **その後気づいた不具合などを修正**

---

## ライセンスについて (License & Modular Isolation)

本プロジェクトは、オープンソースの透明性と利用者の自由度を最大限に高めるため、**フォルダ単位でのライセンス分離設計（カプセル化）** を採用しています。

- **プラグイン本体**: **MIT License**
  - 入出力パーサー（`mmd_parser/`）、自作XPBD物理エンジン（`physics/cpp_engine/`）、解析ツール（`pmx_analyzer/`）、GUI（`ui/`, `ui_editor/`, `ui_other_importer/`）、統合シェーダー・高速化プラグイン（`plugins/mmd_material_plugin/`, `plugins/mmd_fast_plugin/`, `plugins/mmd_motion_plugin/`）、各種変換ユーティリティ（`maya_converters/`, `other_converters/`）等はすべて MIT ライセンスです。
- **Bullet エンジンモジュール (`physics/bullet_engine/`)**: **zlib License**
  - Bullet Physics Library（Erwin Coumans / Bullet 公式）のソースコードを含みます。
- **外部物理ビューア BulletSharp 依存 (`physics/physics_bake_cs/`, `physics/physics_bake_gpu_cs/`, `physics/physics_bridge_cs/`)**: **zlib License**
  - .NET 用 Bullet ラッパーライブラリ BulletSharp（Andres Traks）を含みます。

---

#### 物理演算エンジン

MMDで使用されている物理演算エンジンです。

- [Bullet Physics Library](https://github.com/bulletphysics/bullet3)

#### スペシャルサンクス(謝辞)

以下の方々の資料やソースコード等を拝見し、仕様・挙動を参考にさせていただきました。

- [mmdpaimaya](https://github.com/phyblas/mmdpaimaya)
- [MikuDanceStudio](https://github.com/jstzwj/MikuDanceStudio)
- [Maya MMD Tools](https://github.com/yohawing/maya_mmd_tools)
- [MMD Tips](https://czpanel.com/lecture/mmd/)
- [Toonマップの設定](https://czpanel.com/lecture/mmd/pmxe/toonmap/)
- [スフィアマップの設定](https://czpanel.com/lecture/mmd/pmxe/spheremap/)
- [VMDメモ](https://hariganep.seesaa.net/article/201103article_1.html)
- [PMXエディタ(PMX仕様.txt)](https://kkhk22.seesaa.net/category/14045451-2.html)
- [ＭＭＤモデルの物理演算設定　～剛体編～](https://site.nicovideo.jp/ch/userblomaga_thanks/archive/ar679314)

---

## AIネイティブ開発 (AI-Powered Development)

本プロジェクトは、**最先端AIアシスタント（Antigravity / Gemini / Claude）とのペアプログラミング**により開発されています。

---

## クレジット・ライセンス表記

- **Author**: Hina33
- **Bullet Physics Library**: Copyright (c) 2003-2015 Erwin Coumans (zlib License)
- **BulletSharp**: Copyright (c) 2007-2018 Andres Traks (zlib License)
- **スクリーンショット使用モデル**:
  - 『レミリア・スカーレット』 モデリング・セットアップ：すけ 様（[ニコニ立体: td27083](https://3d.nicovideo.jp/works/td27083)）
  - 『フランドール・スカーレット』 モデリング・セットアップ：すけ 様（[ニコニ立体: td27081](https://3d.nicovideo.jp/works/td27081)）
