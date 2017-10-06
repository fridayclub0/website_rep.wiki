## Talkについて
- つぶやきとそれに対するコメントができるタイムライン
- [talk]で使っている関数はtalk.js内にまとめられている
- talk.jsでは以下の順では記述されていないので注意してね

### function talk_list(mode)
- 全てのつぶやきをデータベースから取ってきて表示する関数。アクセス時一番最初に呼ばれる関数でもある

### function submit_talk()
- つぶやき投稿のための関数

### function submit_comment()
- つぶやきに対するコメントのための関数

### function talk_back()
- つぶやきタイトル一覧に戻る。

### function show_theme(sysid)
- つぶやきの閲覧時につぶやき内容テンプレートをクリーンしつつ新しく選択された内容に更新する関数

### function reload_talk()
- reloadボタンを押した時に呼ばれる関数。つぶやきタイトルリストを読み込み直す

### function gethash()
- ゲストネームとして用いる三文字のランダム文字列を出力する

### function handleFileUpload(files)
- ファイルのアップロードに使う

### function sendFileToServer(formData)
- handleFileUploadで使っている。

### function re_show_theme(sysid)
- check_themeで使っている関数

### function check_theme()
- 新しいコメントをチェックするのに一定時間ごとにデータベースにアクセスする仕組みになってる。ちょっとこれは直さないとまずい
