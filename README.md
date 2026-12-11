# JIS-Deskflow

正式配布版 **1.27.8**。Deskflow 1.27.0を基にしたJISキーボード・クリップボード共有の派生版です。改変・保守: Junichi Ogura。

**[Windows版](https://github.com/jogu6/deskflow-jis-updates/releases/latest/download/JIS-Deskflow-Windows-x64-Setup.exe) ／ [Linux版](https://github.com/jogu6/deskflow-jis-updates/releases/latest/download/JIS-Deskflow-Linux-x86_64.run)**

## 1.27.8の内容

- ファイルはコピー時にパス参照だけを保持し、貼り付け時にコピー元と貼り付け先の間で直接TLS暗号化転送します。サーバーは接続先と許可だけを調整します。
- ファイル本体の先読み・専用ディスクキャッシュを作りません。再接続時も元のパス参照を保持します。
- ファイルからテキスト・画像へ戻す処理順と、Windowsで受信画像を扱う形式を修正しました。
- 操作先画面の最外周1物理ピクセルを白く表示し、0.5秒でフェードイン、続けて0.5秒でフェードアウトします。非同期・最前面・入力透過とし、フォーカスを奪いません。
- Linux受信側のJIS物理キー対応とコア終了時の修正も含みます。

## 導入

WindowsはSetup.exeを実行し、スタートメニューの「JIS-Deskflow → 接続設定（管理者）」から接続先を設定してください。専用サービス・保護された設定を使用します。Windows EXEは未署名です。

Linux/X11は `.run` に実行許可を付けて実行します。ユーザー用Flatpakと自動起動サービスを導入します。Flatpak本体だけを使う場合、自動起動登録は行いません。

ファイル共有は両端を1.27.8へ揃えてください。接続用TCP24800に加え、直接ファイル転送には各コピー元のLANアドレスの **TCP24801** を使います。Windowsファイアウォールでは `deskflow-jis-file-agent.exe` のTCP24801を信頼するLAN内だけに許可してください。公開インストーラーはファイアウォール全体を無効化しません。

既存設定・接続先・証明書・サービスIDは維持します。利用者の個人設定や秘密鍵は配布物へ含めません。

## 配布物

- `JIS-Deskflow-Windows-x64-Setup.exe` / `JIS-Deskflow-1.27.8-Windows-x64-Setup.exe`
- `JIS-Deskflow-Linux-x86_64.run` / `JIS-Deskflow-1.27.8-Linux-x86_64.run`
- `JIS-Deskflow-1.27.8-Linux-x86_64.flatpak`
- `JIS-Deskflow-1.27.8-Windows-x64.zip`
- `JIS-Deskflow-1.27.8-source.zip`
- `SHA256SUMS` / `BUILD-INFO.json` / `THIRD-PARTY-SOURCES.txt`

[公開リリース](https://github.com/jogu6/deskflow-jis-updates/releases/latest)から取得できます。Qt・OpenSSL・libei・libportalの対応ソースも添付しています。

## 確認記録

ネイティブ単体検査はLinux43スイート・2003件、Windows41スイート・2010件で失敗・スキップともに0です。公開する本体実行ファイルは、その検査済みバイナリと同一です。

本人からWindowsの矩形範囲コピー・ペースト、およびLinuxクライアント→Windowsの矩形範囲コピー・ペーストの成功確認を受領しています。自動の実機経路検査には失敗・未成立の記録も残っています。内訳と、変更していないインストーラーメニュー処理の既存検証の出典は `BUILD-INFO.json` に記載しています。今回のテスト作業は本人の指定で終了しており、配布準備で追加の実機検査は行っていません。

## ソースとライセンス

本体はGPL-2.0-only WITH LicenseRef-OpenSSL-Exceptionです。上流の著作権と各第三者ライブラリのライセンスを保持します。対応ソース・ビルド手順はReleaseのsource.zipを参照してください。
