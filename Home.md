# home

## deployメモ
1. scratch組織作成
1. 組織のデフォルト言語を「英語」に変更#2
1. sfdx force:source:push
1. 組織のデフォルト言語を「日本語」に戻す
1. デモ用ユーザアカウント作成
1. 必要に応じて、ProfileにログインIPアドレスを設定する（確認コードが送信されないように
1. データローダでデモデータをUpsertする。OwenerIdはデモユーザのユーザに変更してからUpsertする。（Auto-MatchでIdはマッピング外す）