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
| changeAccoent  | 充值类型 | list |
| ┖ countSum  | 金额(人数) | Integer |
| ┖ accentSum  | 金额 | Double |
| ┖ month  | 日期 | String |
| ┖ className  | 类别名称 | String |

```json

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
            "countSum": 426,
            "consumptionDTOList": [
                {
                    "countSum": 310,
                    "accentSum": null,
                    "month": "2021-03",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 51,
                    "accentSum": null,
                    "month": "2021-03",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 157,
                    "accentSum": null,
                    "month": "2021-04",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 662,
                    "accentSum": null,
                    "month": "2021-04",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 615,
                    "accentSum": null,
                    "month": "2021-05",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 164,
                    "accentSum": null,
                    "month": "2021-05",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 169,
                    "accentSum": null,
                    "month": "2021-06",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 655,
                    "accentSum": null,
                    "month": "2021-06",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 141,
                    "accentSum": null,
                    "month": "2021-07",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 651,
                    "accentSum": null,
                    "month": "2021-07",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 648,
                    "accentSum": null,
                    "month": "2021-08",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 179,
                    "accentSum": null,
                    "month": "2021-08",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 689,
                    "accentSum": null,
                    "month": "2021-09",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 145,
                    "accentSum": null,
                    "month": "2021-09",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 188,
                    "accentSum": null,
                    "month": "2021-10",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 676,
                    "accentSum": null,
                    "month": "2021-10",
                    "id": 115,
                    "className": "食品"
                },
                {
                    "countSum": 213,
                    "accentSum": null,
                    "month": "2021-11",
                    "id": 106,
                    "className": "日用品"
                },
                {
                    "countSum": 697,
                    "accentSum": null,
                    "month": "2021-11",
                    "id": 115,
                    "className": "食品"
                }
            ]
        },
        "changeAccoent": [
            {
                "countSum": 210,
                "accentSum": 172010.0,
                "month": "2021-03",
                "id": null,
                "className": null
            },
            {
                "countSum": 359,
                "accentSum": 337200.0,
                "month": "2021-04",
                "id": null,
                "className": null
            },
            {
                "countSum": 137,
                "accentSum": 128800.0,
                "month": "2021-05",
                "id": null,
                "className": null
            },
            {
                "countSum": 164,
                "accentSum": 161860.0,
                "month": "2021-06",
                "id": null,
                "className": null
            },
            {
                "countSum": 14,
                "accentSum": 8285.0,
                "month": "2021-07",
                "id": null,
                "className": null
            },
            {
                "countSum": 5,
                "accentSum": 106.07,
                "month": "2021-08",
                "id": null,
                "className": null
            },
            {
                "countSum": 2,
                "accentSum": 1500.0,
                "month": "2021-09",
                "id": null,
                "className": null
            },
            {
                "countSum": 1,
                "accentSum": 199.91,
                "month": "2021-10",
                "id": null,
                "className": null
            }
        ]
        "financialOverviewDTO": {
            "lastBalance": 0.0,
            "incomeToday": 0.0,
            "spendToday": 0.0,
            "currentBalance": 0.0
        }
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```