Welcome to the ResShare wiki!

#路由：

注意：所有的数据的url是对应路由加上'/data'，比如我的个人主页/user/profile这个路径的数据源是/user/profile/data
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

搜索引擎: /user/search/?type=xxx+yyy&kw=xxx+yyy


##用户主页
用户主页: /user/profile `(profile.ejs)`

修改个人主页信息: /user/profile/info/edit

重置密码: /user/profile/password/edit

修改头像: /user/profile/avatar/edit 

##我的个人简历主页
我的个人简历主页: /user/resume `(user_resume.ejs)`

上传简历: /user/resume/upload 

更新简历: /user/resume/update

删除简历: /user/resume/delete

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

url

link

subject

content

tag([String])

status(0: 未分享, 1: 已分享)

commments([{uid: xxx, comment: xxx}])






