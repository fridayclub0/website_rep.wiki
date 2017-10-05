## DOM (*要素はそれのidで表す)

- top_menu : 一番上のメニュー、Talk、Login、in dev、・・・となっているやつ
- header : サイトのタイトル部。暫くして表示されるクロックもこの中
    - clockwindow
    - title_logo
- reload_button : いまのところTalkの内容を読み込み直すのにしか使ってない
- alert_box1 : お知らせに使うアラートボックスその１。普段は画面外左に隠れている
- alert_box2 : お知らせアラートボックスその２。その１とは演出が異なる
- content : このウェブサイトの内容部。メニューで表示内容が切り替わる
    - login_index : メニュー[Login]の内容部
        - loginform : ログインできる所
        - profile : ログインすると表示されるプロフィール
    - talk_index : メニューの[Talk]の内容部。つぶやきとかはここ
        - writing_pad_openbutton : 「記事を書く」ってのがこれ
        - theme_list : [Talk]のつぶやきのタイトル一覧 ※id名がわかりづらいので、そのうち「talk_title_list」に変えたい
        - talk_templete : タイトルを選択すると出てくるテンプレート。つまりつぶやきの内容
            - template_header :  つぶやき主のつぶやき内容
            - chattable : それに対するコメント一覧
            - comment_pad : つぶやきに対するコメントを書き込む所



