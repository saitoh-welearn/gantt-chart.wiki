# home

## deployメモ
1. scratch組織作成 "**-d 30**"をつけ忘れないように。作成後、組織の有効期限が30日後になっていることを確認する。
1. 組織のデフォルト言語を「英語」に変更#2
1. sfdx force:source:push
1. 組織のデフォルト言語を「日本語」に戻す
1. デモ用ユーザアカウント作成
1. 必要に応じて、ProfileにログインIPアドレスを設定する（確認コードが送信されないように
1. Resource__c.status__c の項目レベルセキュリティが未設定なので、設定する。
1. データローダでデモデータをUpsertする。OwenerIdはデモユーザのユーザに変更してからUpsertする。（Auto-MatchでIdはマッピング外す）
1. アプリケーションマネージャから「ナビゲーション項目」として「レポート」を追加
1. プロジェクトのページレイアウトで、関連リストに「Allocations」を追加。表示項目は「AllocationName」「Resource」「Status」「StartDate」「EndDate」とし、並び替え項目は「Resource」を選択する。
1. Project__cの「編集ページ」から、デフォルトの関連リストを「関連」に変更。。関連リストを「拡張リスト」に変更。

---

https://medium.com/appiphony-llc/gantt-chart-for-resource-allocations-built-with-lightning-web-components-a9cea89579a7
↑大本のページのdeploy手順はスクラッチ組織向け。trailheadのハンズオン組織等にdeployしようとするとエラーが発生する。
↓のコマンドを使うことでうまくいく。

sfdx force:source:deploy -p "force-app"

