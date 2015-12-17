Welcome to the ResShare wiki!

#路由：

##首页
主页: /  `(home_page.ejs)`

注册: /register `(register.ejs)`

登录: /login `(login.ejs)`

登出: /logout 

验证账户是否激活: /verify

忘记密码: /forgot

重发激活账户邮件: /resend

##新鲜事界面
新鲜事界面: /user `(user.ejs)`

新鲜事数据源: /user/data

搜索引擎: /user/search/?kw=xxx+yyy

搜索结果数据源: /user/search/data


##用户主页
用户主页信息: /user/profile/info `(profile_info.ejs)`

用户主页修改密码: /user/profile/admin `(profile_admin.ejs)`

用户主页主题: /user/profile/topic `(profile_topic.ejs)`

用户主页通知中心 :/user/profile/notification `(profile_notification.ejs)`

修改个人主页信息: /user/profile/info/edit

重置密码: /user/profile/password/edit

修改头像: /user/profile/avatar/edit 

数据源: /user/profile/:uid/data

##我的个人简历主页
我的个人简历主页: /user/resume `(user_resume.ejs)`

上传简历: /user/resume/upload 

删除简历: /user/resume/delete

awsconfig数据源: /user/resume/aws/data

分享简历: /user/resume/share

添加评论: /user/resume/comment(post)

删除评论: /user/resume/comment(delete)

##某个简历页面:
某个简历页面: /resume/:rid `(resume.ejs)`

数据源: /resume/:rid/data

添加评论: /resume/:rid/comment(post)

删除评论: /resume/:rid/commment(delete)






#DB
##User DB
username

first name

lastname

uid

email(unique)

password

status(0:未激活, 1:激活)

company

interested_field([String])

avatar({url: xxx, aid: xxx})

##Redis
token -> uid

##Resume DB
uid

username

rid

avatar({url: xxx, aid: xxx})

url

link

subject

content

tag([String])

status(0: 未分享, 1: 已分享)

commments([{uid: xxx, comment: xxx}])

#数据格式
新鲜事界面:{"user": UserDB, "resume": [ResumeDB]}

搜索结果显示界面: [ResumeDB]

用户主页: [UserDB]

用户简历主页: [ResumeDB]

上传，删除简历传给前端awsconfig: {"accessKeyId": xxx, "secretAccessKey": xxx, "region": xxx}

某个简历: [ResumeDB]









