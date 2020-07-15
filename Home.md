#### 请求URL
- http://localhost:3000/api/authinfo 

##### 简要描述
-用户每次操作前判断用户是否登录,如果登录返回用户信息，没有登录则跳转登录．

  
##### 请求方式
- GET 


##### 返回示例 

```
登录后
{
"user": {
"login": "g1050",
"id": 46085963,
"node_id": "MDQ6VXNlcjQ2MDg1OTYz",
"avatar_url": "https://avatars2.githubusercontent.com/u/46085963?v=4",
"gravatar_id": "",
"url": "https://api.github.com/users/g1050",
"html_url": "https://github.com/g1050",
"followers_url": "https://api.github.com/users/g1050/followers",
"following_url": "https://api.github.com/users/g1050/following{/other_user}",
"gists_url": "https://api.github.com/users/g1050/gists{/gist_id}",
"starred_url": "https://api.github.com/users/g1050/starred{/owner}{/repo}",
"subscriptions_url": "https://api.github.com/users/g1050/subscriptions",
"organizations_url": "https://api.github.com/users/g1050/orgs",
"repos_url": "https://api.github.com/users/g1050/repos",
"events_url": "https://api.github.com/users/g1050/events{/privacy}",
"received_events_url": "https://api.github.com/users/g1050/received_events",
"type": "User",
"site_admin": false,
"name": null,
"company": null,
"blog": "",
"location": "China XI'an",
"email": null,
"hireable": null,
"bio": null,
"twitter_username": null,
"public_repos": 16,
"public_gists": 0,
"followers": 7,
"following": 16,
"created_at": "2018-12-23T12:29:08Z",
"updated_at": "2020-07-12T03:17:05Z"
},
"randomUid": "",
"mixinAuth": false,
"foxoneAuth": false,
"envs": {
"GITHUB_CLIENT_ID": "XXX",
"GITHUB_OAUTH_CALLBACK": "XXX",
"MIXIN_CLIENT_ID": "XXX"
}
}
未登录
{
"user": null,
"randomUid": "Yy8giH29E7C69Phv8CUURznIGsO0kCZ-Z9SvLYg3_v0",
"mixinAuth": false,
"foxoneAuth": false,
"envs": {
"GITHUB_CLIENT_ID": "XXX",
"GITHUB_OAUTH_CALLBACK": "XXX",
"MIXIN_CLIENT_ID": "XXX"
}
}
```

##### 返回参数说明 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|user |object   |github登录用户的相关信息  |
|randomUid |string   |githuboauth认证时的state  |
|mixinAuth |bool   |是否绑定mixin  |
|foxoneAuth |bool |是否绑定foxone  |
|envs |object |配置文件中读取的信息  |

##### 备注 

- 更多返回错误代码请看首页的错误代码描述,XXX为隐去的个人信息．