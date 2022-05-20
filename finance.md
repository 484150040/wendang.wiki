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



#### 接口名称：充值类型 下钻联动

#### 请求方式：GET

##### URL：http://192.168.11.93:8112/api/order/selectChangeType

##### 请求参数：application/json

|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId| 监所编号 | String | true |
| startTime  | 开始时间 | String | false |
| endTime  | 结束时间 | String | false |

##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :----|
| changeAccoent  | 充值类型 | list |
| ┖ countSum  | 金额(人数) | Integer |
| ┖ accentSum  | 金额 | Double |
| ┖ month  | 日期 | String |
| ┖ className  | 类别名称 | String |

```json
{
    "data": [
        {
            "countSum": null,
            "accentSum": 3720600.25,
            "month": null,
            "id": null,
            "className": "窗口收款",
            "prisonerId": null
        },
        {
            "countSum": null,
            "accentSum": 999475.68,
            "month": null,
            "id": null,
            "className": "收押收款",
            "prisonerId": null
        },
        {
            "countSum": null,
            "accentSum": 2281365.0,
            "month": null,
            "id": null,
            "className": "汇款收款",
            "prisonerId": null
        },
        {
            "countSum": null,
            "accentSum": 44994.87,
            "month": null,
            "id": null,
            "className": "投牢未收收款",
            "prisonerId": null
        }
    ],
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```
#### 接口名称：充值记录 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8112/api/order/selectRechargeRecord

##### 请求参数：application/json

|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId| 监所编号 | String | true |
| startTime  | 开始时间 | String | false |
| endTime  | 结束时间 | String | false |

##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :----|
| consumptionResul  | 消费趋势 | ConsumptionResul |
| ┖ countSum  | 每月平均金额 | Double |
| ┖ consumptionDTOList  | 类型集合 | List |
| ┖ ┖ countSum  | 金额(人数) | Integer |
| ┖ ┖ accentSum  | 金额 | Double |
| ┖ ┖ month  | 日期 | String |
| ┖ ┖ className  | 类别名称 | String |
| ┖ capitaConsumption  | 人均消费 | List |
| ┖ ┖ countSum  | 金额(人数) | Integer |
| ┖ ┖ accentSum  | 金额 | Double |
| ┖ ┖ month  | 日期 | String |
| ┖ ┖ className  | 类别名称 | String |
| changeAccoent  | 充值趋势 | list |
| ┖ countSum  | 金额(人数) | Integer |
| ┖ accentSum  | 金额 | Double |
| ┖ month  | 日期 | String |
| ┖ className  | 类别名称 | String |
| financialOverviewDTO  | 财务今日概况 | FinancialOverviewDTO |
| ┖ lastBalance  | 上期结余 | Double |
| ┖ incomeToday  | 今日收入 | Double |
| ┖ spendToday  | 今日支出 | Double |
| ┖ currentBalance  | 本期结余 | Double |
```json
{
    "data": {
        "consumptionResul": {
            "countSum": null,
            "capitaConsumption": [
                {
                    "countSum": null,
                    "accentSum": 379.14,
                    "month": "2022-01",
                    "id": null,
                    "className": null,
                    "prisonerId": null
                },
                {
                    "countSum": null,
                    "accentSum": 301.38,
                    "month": "2022-02",
                    "id": null,
                    "className": null,
                    "prisonerId": null
                },
                {
                    "countSum": null,
                    "accentSum": 314.51,
                    "month": "2022-03",
                    "id": null,
                    "className": null,
                    "prisonerId": null
                },
                {
                    "countSum": null,
                    "accentSum": 54.26,
                    "month": "2022-04",
                    "id": null,
                    "className": null,
                    "prisonerId": null
                }
            ],
            "consumptionDTOList": [
                {
                    "countSum": 16.11,
                    "accentSum": null,
                    "month": "2022-01",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 158.66,
                    "accentSum": null,
                    "month": "2022-01",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 15.99,
                    "accentSum": null,
                    "month": "2022-02",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 151.84,
                    "accentSum": null,
                    "month": "2022-02",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 16.2,
                    "accentSum": null,
                    "month": "2022-03",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 148.84,
                    "accentSum": null,
                    "month": "2022-03",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 14.11,
                    "accentSum": null,
                    "month": "2022-04",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 192.59,
                    "accentSum": null,
                    "month": "2022-04",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                }
            ]
        },
        "consumptionResuleMap": {
            "食品": [
                {
                    "countSum": 158.66,
                    "accentSum": null,
                    "month": "2022-01",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 151.84,
                    "accentSum": null,
                    "month": "2022-02",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 148.84,
                    "accentSum": null,
                    "month": "2022-03",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                },
                {
                    "countSum": 192.59,
                    "accentSum": null,
                    "month": "2022-04",
                    "id": 115,
                    "className": "食品",
                    "prisonerId": null
                }
            ],
            "日用品": [
                {
                    "countSum": 16.11,
                    "accentSum": null,
                    "month": "2022-01",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 15.99,
                    "accentSum": null,
                    "month": "2022-02",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 16.2,
                    "accentSum": null,
                    "month": "2022-03",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                },
                {
                    "countSum": 14.11,
                    "accentSum": null,
                    "month": "2022-04",
                    "id": 106,
                    "className": "日用品",
                    "prisonerId": null
                }
            ]
        },
        "changeAccoent": [
            {
                "countSum": 3.0,
                "accentSum": 518.13,
                "month": "2022-04",
                "id": null,
                "className": null,
                "prisonerId": null
            }
        ],
        "financialOverviewDTO": {
            "lastBalance": 0.0,
            "incomeToday": 0.0,
            "spendToday": 0.0,
            "currentBalance": 1012.5
        }
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```