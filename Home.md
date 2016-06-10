# プログラミング教室HP作成Wiki

## Spec
- CentOS 7(仮)
- Python 3.5.1
- Django 1.9.6
- Mysql 5.7.13(仮)

## [[画面|Pages]]
画面の切り分け、優先度設定

## [[開発フロー|develop_flow]]
開発の大体の手順

## 必要な技術
- ユーザ管理  
  DB管理
- セッション管理  
  ログインログアウト
- 掲示板ログの保存  
  DB管理
- 掲示板の書き込み通知システム(優先度は低めにしたい)  
  あると便利だし生徒の書き込みに気が付けないとまずい...  
  まずはメールで通知を目指す

## モデルなどの設定
とりあえず思いついたものだけ。他にもあるか...?
- User  
  ユーザのデータを持つ
  + id(一意なid)
  + lname(last name 苗字)
  + fname(first name 名前)
  + type(生徒, 講師など)
  + email
  + password
  + last_login_time(最終ログイン日 要るか...?)
  + login_id(emailを使うなら要らない)
  + icon(アイコン画像 優先度 低)
- Log(いい感じの名前募集)  
  掲示板のレスのデータを持つ
  + id(一意なid)
  + user_id(Userと紐づくid)
  + contents(内容)
  + posted_time(送信日時)
  + edited_time(編集日時)
  + deleted_time(削除日時)


