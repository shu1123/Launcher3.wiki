## 1、backupAgent简介
作用：设置备份代理来备份数据

备份内容：持久性的数据，包括数据库、共享文件以及自己的配置信息

使用场景：恢复出厂设置或是转移到另外一个设备上，系统会在应用程序重新安装时自动恢复备份数据。

## 2、使用方法
1、创建一个自己的MyBackupAgent继承BackupAgent，会自动实现onBack和onRestore方法

2、在AndroidManifest.xml中的application中添加android:backupAgent=".MyBackupAgent"

3、