# 根据用户uid爬取数据
## 目录位置
 /src/main/java/GetStatus目录下的GetStatus_ori.java用来根据用户uid爬取数据，GetStatus.java是它的另一个版本。
## 输入输出
需要提供名为uid_status的用户uid文件，其中每一行为一个uid值。每一个uid对应一个通过该uid爬取到的微博文本，由于微博接口的限制，最多爬取该用户最近2000条的微博数据。