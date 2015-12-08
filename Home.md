Welcome to the ResShare wiki!

#路由：

注意：所有的数据的url是对应路由加上'/data'，比如我的个人主页/user/profile这个路径的数据源是/user/profile/data
##首页(/)
主页: /

注册: /register

登录: /login

登出: /logout

验证账户是否激活: /verify

忘记密码: /forgot

重发激活账户邮件: /resend

##我的个人主页(/user/profile)
我的个人主页: /user/profile

修改个人主页信息: /user/profile/edit

重置密码: /user/profile/password/reset

修改头像: /user/profile/avatar

添加评论: /user/profile/reply(post)

删除评论: /user/profile/reply(delete)


##我的个人简历主页(/user/profile/resume)
上传简历: /user/profile/resume/upload

更新简历: /user/profile/resume/update

删除简历: /user/profile/resume/delete

##发布简历页面(/user/profile/resume/publish)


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






