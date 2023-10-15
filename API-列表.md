## 在请求前……

以下所有请求均需要在请求头加入 API 密钥，如果你没有，请参考申请成为开发者获取。

请求头示例：
```
Authorization: 9sKKK47Ewi20OroB8mhr_0zOiHO3n7jwTaU9atcf2dc=
```

## 舞萌 DX

### POST `/api/v0/maimai/player`

创建玩家信息。

#### 请求体

| 字段名 | 字段类型 | 说明 |
|-|-|-|
| `name` | `string` | 玩家游戏内名称 |
| `rating` | `int` | 玩家 DX Rating |
| `friend_code` | `int` | 玩家好友码 |
| `trophy` | [`Trophy`](#Trophy) | 玩家称号 |
| `course_rank` | `int` | 玩家段位 |
| `class_rank` | `int` | 玩家阶级 |
| `star` | `int` | 玩家搭档觉醒数 |
| `icon_url` | `string` | 玩家头像 URL |
| `rating_rank_url` | `string` | 玩家 DX Rating 背景图 URL |
| `course_rank_url` | `string` | 玩家段位图 URL |
| `class_rank_url` | `string` | 玩家阶级图 URL |
