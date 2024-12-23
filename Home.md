Welcome to the AutoCheckBJMF wiki!

---
# 1.程序安装
# Windows
前往 [Releases](https://github.com/Yaklo/AutoCheckBJMF/releases) 下载最新版
随便放到一个目录双击打开即可

# 2.程序配置
在使用前需要准备如下参数进行配置
`班级ID` `签到范围内的经纬度与海拔` `登录Cookie`
## Cookie
使用任意电脑浏览器，打开开发者模式（`F12`）访问 https://k8n.cn/student/login
仅尝试过微信扫码登录，其他登录方式或许也可以
登录后点击 `student` 找到请求标头，复制 `remember_student_59ba36addc2b2f9401580f014c7f58ea4e30989d=***` 字段即为您的Cookie
![image](https://github.com/user-attachments/assets/0d73d909-fda4-4e57-81bd-77b42f825309)
在添加Cookie时可以使用以下格式对Cookie进行备注，备注部分不会被当作参数传到班级魔方上，可以自行查看源码确认
`username=<备注>;remember_student_59ba36addc2b2f9401580f014c7f58ea4e30989d=***`
例如
`username=Yaklo;remember_student_59ba36addc2b2f9401580f014c7f58ea4e30989d=123456Test`
有备注与无备注的区别
![image](https://github.com/user-attachments/assets/4aa61e3f-c5df-4eec-aa7e-d6ebae601f98)
## 班级ID
点进您的班级，URL上这串数字即是您的班级ID
![image](https://github.com/user-attachments/assets/fc5e7f86-18c1-4bc8-a491-9c73fb283f45)
## 定位
访问腾讯位置服务 https://lbs.qq.com/getPoint/ 找到您的位置复制经纬度，请注意获取到的经纬度请自行补全至 **8位小数** ，用于以此为基准的小范围的随机定位，这个随机距离大概有半径25米左右。
海拔在有的手机的指南针app上可以查看，不够似乎不验证该参数，也可以10-50随便写一个

# 其他帮助
访问原项目的Wiki查看更多帮助 https://github.com/JasonYANG170/AutoCheckBJMF/wiki
*虽然相比原项目修改了很多代码，但基础逻辑还是一样的，应该通用吧*