# Tja-Editor3 — 無料のTJA譜面エディター

しんてぃ開発のTJA譜面作成・編集アプリです。同名の別ソフトと区別するため、旧称「TJA Editor」から **Tja-Editor3** に改名しました。

音源からの自動採譜、下位難易度の譜面生成、波形を使ったノート編集、多重スクロール、譜面分岐、音源編集、演奏動画のMP4撮影に対応します。

再生中の譜面編集と、画面／GOGO／1小節／4小節のループ再生に対応。ループの待機は1/4小節刻みで、待機中はメトロノームが鳴ります。独立した編集バーと爆弾音符（C）も利用できます。ループ中も↑／↓でグリッドを変更し、←／→で編集バーを移動できます。

ノーツ・イベントの説明欄に現在の配置キーを表示し、未選択時は基本操作を案内します。リアルタイム入力 Ctrl+Alt+R、試し叩き Ctrl+Alt+P、メトロノーム Ctrl+M、ループ Ctrl+Alt+L はキー設定で変更できます。撮影時の爆弾音符は判定位置を通過し、初期フォントは大江戸です（未インストールの場合は代替書体）。

太鼓の達人風の創作譜面づくりを支援する、個人開発の非公式ツールです。太鼓さん次郎・太鼓さん大次郎・TJAPlayer3・OpenTaikoなどで使われるTJA形式の作成・編集を行えます。対応命令はプレイヤーごとに異なります。

[創作譜面・TJA作成の始め方](https://sinty0506.github.io/Tja-editor-releases/about.html)

## Web版（インストール不要）

[ブラウザーでTja-Editor3を使う](https://sinty0506.github.io/Tja-editor-releases/) / [Tja-Editor3について](https://sinty0506.github.io/Tja-editor-releases/about.html)

音源・動画は端末内で処理します。「保存」で音源付きの編集ZIP、「書き出し」でTJA＋OGGのZIPをダウンロードできます。閉じる前に保存してください。
MP4撮影・PNG保存・ローカル動画の読み込み・音源編集・試し叩きに対応します。PC音録音はブラウザーの共有機能に依存します。YouTube URLからの直接読み込みはWindows版をご利用ください。

## Windows版

[Windows版の紹介・インストール案内](https://sinty0506.github.io/Tja-editor-releases/desktop.html)

最新のWindows配布版は [20261119-rc1](https://github.com/sinty0506/Tja-editor-releases/releases/tag/windows-20261202-rc2) です。
[Windows x64用ZIPをダウンロード](https://github.com/sinty0506/Tja-editor-releases/releases/latest/download/Tja-Editor3-Windows-x64.zip)（約180.0MB）。

等速化・加減速カーブ・周期スクロール、演出コピー、範囲の変形／反転、プリセット、詳細統計、分岐譜面のPNG出力を収録しています。

ZIPをすべて展開し、フォルダー内の **Tja-Editor3.exe** を起動してください。exeだけを取り出さず、フォルダー一式を保持してください。
コード署名はありません。各リリースに照合用SHA-256を添付しています。

既存の `.tjaproj` / `.tjadanproj` を引き続き使用できます。名称変更のためにプロジェクト形式やキー設定の保存キーを変更していません。

Windows版はファイルへの直接保存、YouTubeの音源・動画URLからの読み込み、MP4／MKV撮影、譜面ごとの撮影素材・配置の保存に対応します。
撮影では2譜面比較・全難易度・分岐3／6譜面を表示できます。多重スクロールの追加レーン、個別の表示用BPM・HS、レーン結合とTJA出力にも対応します（通常SCROLL）。

詳しい操作はZIP内の「はじめに.txt」「Windows版操作ガイド.md」「撮影機能ガイド.md」を参照してください。

配布版は独自のCanvas描画を使用し、既存のゲームスキン・ゲーム音源・曲や動画素材を同梱しません。撮影フォントは各PCにインストールされたものを使用します。第三者ソフトウェアのライセンス・出典・FFmpegのソース情報とビルド設定を同梱しています。

このリポジトリは配布専用です。開発用リポジトリの内容や個人用スキン版は公開していません。


## Webサイトの公開・更新

Web版とWindows版の紹介ページはGitHub Pagesで配信しています。閲覧にChatGPTやGitHubのログインは不要です。更新方法は [DEPLOYMENT.md](DEPLOYMENT.md) を参照してください。


Windows版 2026-12-02：入力遅延20打・BPM範囲測定・書き出し方式選択・設定と編集の改善を反映。揺れ解析と個人利用専用の撮影機能・素材は含みません。


Windows版 2026-12-02 rc2：BPM範囲測定に1/2小節を追加。前後の完全な無音カットは新規作成画面と音源編集へ移動しました。
