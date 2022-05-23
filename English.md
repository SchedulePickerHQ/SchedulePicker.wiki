# How to use

1. Right click on text area.
1. Set a cursor on "ScheduePicker" from menu.
1. Select a schedule to insert.
1. The schedule will be inserted on the text area.

### Note
- If you install SchedulePicker but it doesn't work, restart or update your browser.
- Private appointments is displayed as "Private appointment".

# Settings

<img width="540" alt="設定画面" src="https://user-images.githubusercontent.com/17245737/135627277-623136a2-e4bc-4caa-b8e7-b55b46b7d63e.png">

## Contents displayed on menu

- You can select contents on menu.

## Markup language

- You can select the markup language for inserting a schedule.
- HTML and Markdown are available.

## My Group

If "Pick the schedules of My Group" is checked in settings, you can insert the schedules of My Group's members.

1. Create My Group from Garoon settings ([help](https://jp.cybozu.help/g/en/user/personal/mygroup.html)).
1. Click "Update My Group" on menu.
1. Created My Group shows up on menu.

## Templates

- Placeholders are available for building your own template on inserting a schedule.

example:

<img width="540" alt="設定画面のテンプレート設定例" src="https://user-images.githubusercontent.com/17245737/142363798-8e366a14-d9ad-42a8-a518-12c586fa92ba.png">

placeholders:

|Placeholder|Description|
|:---|:---|
|{%TODAY%}|Today|
|{%TOMORROW%}|Tomorrow|
|{%YESTERDAY%}|Yesterday|
|{%NEXT_BUSINESS_DAY%}|Next business day|
|{%PREVIOUS_BUSINESS_DAY%}|Previous business day|
|{%TODAY_EVENTS%}|Today events|
|{%TOMORROW_EVENTS%}|Tomorrow events|
|{%YESTERDAY_EVENTS%}|Yesterday events|
|{%NEXT_BUSINESS_DAY_EVENTS%}|Next business day events|
|{%PREVIOUS_BUSINESS_DAY_EVENTS%}|Previous business day events|