# JIS-Deskflow

Windows正式配布版 **1.27.11**。Linuxの既存配布版は **1.27.8** です。Deskflow 1.27.0を基にしたJISキーボード・クリップボード共有の派生版です。改変・保守: Junichi Ogura。

**[Windows版](https://github.com/jogu6/deskflow-jis-updates/releases/latest/download/JIS-Deskflow-Windows-x64-Setup.exe) ／ [Linux版](https://github.com/jogu6/deskflow-jis-updates/releases/download/v1.27.8/JIS-Deskflow-Linux-x86_64.run)**

## 1.27.11の内容

WindowsでのJIS配列のキー送信を修正し、かな・記号キーを物理位置どおりに扱うようにしました。サービス設定失敗時の診断ログを改善しました。

これまでの未公開候補で確認した、次の修正も含みます。

- Windowsの導入・削除処理を64bit化し、端末ウィンドウの表示、初回設定、失敗時の案内を修正しました。
- 設定画面の管理者確認、起動ボタン、接続先指紋の保存を修正しました。

## 導入と更新

WindowsはSetup.exeを実行し、スタートメニューの「JIS-Deskflow → 接続設定（管理者）」から接続先を設定してください。専用サービスと保護された設定を使用します。Windows EXEは未署名です。

既存のWindows環境は、同じSetup.exeで更新できます。実行ファイル一式のZIPも配布します。既存設定・接続先・証明書・サービスIDを維持します。利用者の個人設定や秘密鍵は配布物へ含めません。

Windows同士で使用する場合は、両端を1.27.11へ揃えてください。接続用TCP24800に加え、直接ファイル転送には各コピー元のLANアドレスのTCP24801を使います。ファイアウォールの許可は信頼する相手と対象プログラムに限定してください。

Linux/X11の既存配布版1.27.8は従来のリリースから取得できます。今回Linuxの新規ビルドは行っていません。

## 配布物

- JIS-Deskflow-Windows-x64-Setup.exe / JIS-Deskflow-1.27.11-Windows-x64-Setup.exe
- JIS-Deskflow-1.27.11-Windows-x64-Service-Setup.exe
- JIS-Deskflow-Windows-x64.zip / JIS-Deskflow-1.27.11-Windows-x64.zip
- JIS-Deskflow-source.zip / JIS-Deskflow-1.27.11-source.zip
- JIS-Deskflow-1.27.11-compiled-source.zip
- version.txt / SHA256SUMS / BUILD-INFO.json / THIRD-PARTY-SOURCES.txt

[公開リリース](https://github.com/jogu6/deskflow-jis-updates/releases/latest)に、インストーラー・更新用ZIP・対応ソース・検証範囲を添付しています。

## 確認記録

Windowsの今回の変更に対応したJISキー検査1,821件とWindows API検査4件が成功し、失敗・エラー・未実施はすべて0件です。送信側は全109キーについて512通りの修飾状態と押下・反復・解放の入力情報を検査しています。

X260をサーバー、PC3020をクライアントとして1.27.11を導入し、両端のサービス稼働と再接続を確認しました。本人から実入力の確認済みという申告を受領しています。自動の実入力検査は成立せず、成功件数に含めていません。

導入・削除の既存必須13項目は、対象実装の一致を照合して再利用しています。過去版の全検査を今回再実行したという意味ではありません。実際の検証範囲と元のビルド入力はBUILD-INFO.jsonに記録します。

## ソースとライセンス

本体はGPL-2.0-only WITH LicenseRef-OpenSSL-Exceptionです。上流の著作権と各第三者ライブラリのライセンスを保持します。対応ソース・ビルド手順はReleaseのsource.zipを参照してください。第三者ソースの版と入手先はTHIRD-PARTY-SOURCES.txtに記載しています。
