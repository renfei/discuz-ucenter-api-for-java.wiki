原文：[https://code.google.com/archive/p/discuz-ucenter-api-for-java/wikis/logout.wiki](https://code.google.com/archive/p/discuz-ucenter-api-for-java/wikis/logout.wiki)

```java
Client uc = new Client();

//setcookie('Example_auth', '', -86400); // 生成同步退出的代码 String $ucsynlogout = uc.uc_user_synlogout(); System.out.println("退出成功"+$ucsynlogout);
```