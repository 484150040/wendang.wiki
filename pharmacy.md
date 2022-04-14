### 实战驾驶舱药房接口

#### 接口名称：药房当天长期用药人数与总人数的比例统计

#### 请求方式：POST

##### URL：http://192.168.11.93:8113/api/medicalOrderManagement/selectMedication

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
| countSum  | 短期用药 | Integer |
| longSum  | 长期用药 | Integer |
| numSum  | 每月就医 | Integer |
| oldCountSum  | 当前短期用药 | Integer |
| oldLongSum  | 当前长期用药 | Integer |
| oldNumSum  | 当前就医情况 | Integer |
```json
{
    "data": {
        "countSum": 0,
        "longSum": 0,
        "numSum": 0,
        "oldCountSum": 2,
        "oldLongSum": 1,
        "oldNumSum": 3
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

#### 接口名称：医疗情况分析 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8113/api/medicalOrderManagement/selectMedicationCondition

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
| etiologicalSymptoms  | 获取长期用药人员病因症状情况 | list |
| ┖month  | 日期 | String |
| ┖name  | 名称 | String |
| ┖countSum  | 人数 | String |
| distribution  | 监区人数分布 | list |
| ┖month  | 日期 | String |
| ┖name  | 名称 | String |
| ┖countSum  | 人数 | String |
| diseaseType  | 疾病类型 | list |
| ┖month  | 日期 | String |
| ┖name  | 名称 | String |
| ┖countSum  | 人数 | String |

```json
{
    "data": {
        "etiologicalSymptoms": [
            {
                "month": null,
                "name": "冠心病",
                "countSum": 1
            },
            {
                "month": null,
                "name": "高血压病",
                "countSum": 3
            }
        ],
        "distribution": [
            {
                "month": null,
                "name": "监区01",
                "countSum": 47
            },
            {
                "month": null,
                "name": "监区02",
                "countSum": 4
            },
            {
                "month": null,
                "name": "监区04",
                "countSum": 33
            },
            {
                "month": null,
                "name": "监区06",
                "countSum": 2
            },
            {
                "month": null,
                "name": "监区11",
                "countSum": 6
            }
        ],
        "diseaseType": [
            {
                "month": null,
                "name": "外用药",
                "countSum": 40
            },
            {
                "month": null,
                "name": "口服药",
                "countSum": 544
            },
            {
                "month": null,
                "name": "注射药",
                "countSum": 18
            },
            {
                "month": null,
                "name": "喷雾剂",
                "countSum": 1
            }
        ]
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```