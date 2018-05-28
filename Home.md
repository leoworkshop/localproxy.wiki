Welcome to the localproxy wiki!

well the first I need to prepare a properties file.

localproxy.properties

`remoteProxy=192.168.xx.xx`
`remoteProxyPort=8080`
`localProxyPort=8080`
`keyword=google`


-- 通知方法 --
Java のメッセージボックスで検出した情報をユーザーに通知する。
メッセージボックスを表示されるため、処理を止まるとまずいので、非同期処理で通知画面を表示する。

JOptionPane.showMessageDialog(null, "I wanna to tell you that ...", JOptionPane.WARNING_MESSAGE);

メッセージボックスが表示されましたが、前面に出したいですが。。。
メソッドsetAlwaysOnTop はJOptionPaneに存在しない。
しょうがないが、次のように実装してみる。

`Thread thread = new Thread(new Runnable(){`
  `@Override`
  `public void run() {`
    `JFrame frame = new JFrame();`
    `frame.setAlwaysOnTop(true);`
    `JOptionPane.showMessageDialog(null, "I wanna to tell you that ...", JOptionPane.WARNING_MESSAGE);`
    `frame.setAlwaysOnTop(false);`
  `}`
`});`
`thread.start();`




