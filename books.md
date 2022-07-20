### 实战驾驶舱财务接口

#### 接口名称：消费金额

#### 请求方式：POST

##### URL：http://192.168.11.93:8112/api/order/selectConsumption

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonId  | 监所编号 | String | true |
  
```json
{
    "prisonId":"330181111"
}
```
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| countSum  | 每月平均金额 | Double |
| consumptionDTOList  | 类型集合 | List |
| ┖countSum  | 金额(人数) | Integer |
| ┖accentSum  | 金额 | Double |
| ┖month  | 日期 | String |
| ┖className  | 类别名称 | String |
```json
{
    "data": {
        "countSum": 0,
        "consumptionDTOList": []
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

