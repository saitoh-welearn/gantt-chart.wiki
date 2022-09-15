# Deploy時の注意事項

### 1. 「sfdx force:org:create -s -f config/project-scratch-def.json -a gantt-chart」を実行するを以下のエラーが発生する。
![image](https://user-images.githubusercontent.com/113448919/190298882-8cde0ebc-3f47-4c14-9b05-edd93fa31e31.png)

対処：project-scratch-def.jsonをエラーメッセージに従い修正してから、コマンドを実行する。
![image](https://user-images.githubusercontent.com/113448919/190299202-36f0a892-af51-4ef6-bee2-2d02d2ebbc82.png)

# 組織のデフォルト言語を「英語」にしておく必要がある。
設定→会社の設定→組織情報→「編集」ボタンをクリック→「言語のデフォルト値」を「英語」に変更して保存。
![image](https://user-images.githubusercontent.com/113448919/190302551-4cb98b2a-9b33-4830-97e1-161ac60d5dc4.png)
