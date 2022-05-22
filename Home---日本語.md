# 使い方

1. テキスト入力できるところで右クリック
1. メニューから「SchedulePicker」にカーソルを合わせる
1. 挿入したい予定の種類を選択
1. 選択した予定が挿入される

### 注意事項
- 拡張機能をインストールしても動作しない場合はブラウザを更新、または再起動をしてください
- 非公開予定は「非公開予定」と表示されます

# 設定
<img width="540" alt="設定画面" src="https://user-images.githubusercontent.com/17245737/135627277-623136a2-e4bc-4caa-b8e7-b55b46b7d63e.png">

## メニューの表示

- メニューに表示する項目を選択できます。

## 記法

- 選択した記法で予定を挿入することができます。
- HTML, Markdown に対応しています。

## Myグループ

設定画面で「Myグループの予定を取得する」にチェック✅を入れると、Myグループに追加したメンバーの予定を取得できるようになります。

1. GaroonでMyグループを設定する([ヘルプ](https://jp.cybozu.help/g/ja/user/personal/mygroup.html))
1. メニューから「Myグループを更新する」をクリックする
1. メニューに1で設定したMyグループが表示される

## テンプレート

- プレースホルダーを使用して挿入する予定を自分好みにカスタマイズすることができます。

例：

<img width="540" alt="設定画面のテンプレート設定例" src="https://user-images.githubusercontent.com/17245737/142363798-8e366a14-d9ad-42a8-a518-12c586fa92ba.png">


プレースホルダーの一覧：
|プレースホルダー|説明|
|:---|:---|
|{%TODAY%}|今日の日付|
|{%TOMORROW%}|明日の日付|
|{%YESTERDAY%}|昨日の日付|
|{%NEXT_BUSINESS_DAY%}|翌営業日の日付|
|{%PREVIOUS_BUSINESS_DAY%}|前営業日の日付|
|{%TODAY_EVENTS%}|今日の予定|
|{%TOMORROW_EVENTS%}|明日の予定|
|{%YESTERDAY_EVENTS%}|昨日の予定|
|{%NEXT_BUSINESS_DAY_EVENTS%}|翌営業日の予定|
|{%PREVIOUS_BUSINESS_DAY_EVENTS%}|前営業日の予定|