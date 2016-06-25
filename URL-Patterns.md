## 说明

1. `HOSTNAME` 是 `http://www.chexie.net` or `http://chexie.net`
2. **旧 Pattern** 一栏对应的是现有论坛的页面，以便对应
3. 这只是一个草稿，欢迎补充和修改，欢迎提出任何意见和建议

***

页面内容 | 新 Pattern | 旧 Pattern (Just for reference) | 备注
--- | --- | --- | ---
首页 | `$HOSTNAME/` | `$HOSTNAME` | 
登录页面 | `$HOSTNAME`/login/ | `$HOSTNAME/bbs/login/` |
版面列表 | `$HOSTNAME/boards` | `$HOSTNAME/bbs/index/` | 可以考虑将这个页面包含到首页中
主题列表 | `$HOSTNAME/board/<bid>/[page/<pid>/]` | `$HOSTNAME/bbs/main/?bid=<bid>[&p=<pid>]` |
精华列表 | `$HOSTNAME/board/<bid>/featured/[page/<pid>/]` | `$HOSTNAME/bbs/main/?bid=<bid>&p=<pid>&extr=1` |
帖子列表 | `$HOSTNAME/thread/<tid>/[page/<pid>/]` | `$HTOSTNAME/bbs/content/?bid=<bid>&tid=<tid>[&p=<pid>]` |
帖子页面 | `$HOSTNAME/post/<pid>/` | `$HOSTNAME/bbs/content/?bid=<bid>&tid=<tid>&see_lz=1` | 单独某个帖子的页面（现有论坛貌似只有看lz帖的）
用户页面 | `$HOSTNAME/user/<uid>/` | `$HOSTNAME/bbs/user/?name=<uid>` |
个人资料 | `$HOSTNAME/profile/` | `$HOSTNAME/bbs/home/` |
通知页面 | `$HOSTNAME/notification/` | - | 现有论坛包含在了个人资料页面中
修改密码 | `$HOSTNAME/password/change/` | - | 现有论坛包含在了个人资料页面中
忘记密码 | `$HOSTNAME/password/forget/` | - | 