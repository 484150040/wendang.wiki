### 实战驾驶舱伙房接口

#### 接口名称：伙食保障情况

#### 请求方式：POST

##### URL：http://192.168.11.93:8111/api/visual/kitchenType/selectKitchenTypeCount

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId  | 监所编号 | String | true |
  
```json
{
    "prisonHouseId":"330181111"
}
```
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| actualNum  | 实际数量 | list |
| ┖total  | 总数 | Integer |
| ┖name  | 名称 | Double |
```json
{
    "data": {
        "maxNum": [],
        "minNum": [],
        "actualNum": [
            {
                "total": "0.7",
                "name": "蛋鱼",
                "minNum": "0",
                "maxNum": "0"
            },
            {
                "total": "35.720000000000006",
                "name": "豆制品",
                "minNum": "0",
                "maxNum": "0"
            },
            {
                "total": "7.58",
                "name": "果蔬",
                "minNum": "0",
                "maxNum": "0"
            },
            {
                "total": "7.568000000000001",
                "name": "粮食",
                "minNum": "0",
                "maxNum": "0"
            },
            {
                "total": "0.04",
                "name": "食油",
                "minNum": "0",
                "maxNum": "0"
            },
            {
                "total": "16.909999999999997",
                "name": "肉食",
                "minNum": "0",
                "maxNum": "0"
            }
        ]
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

#### 接口名称：病号餐人数 消费记录窗口

#### 请求方式：GET

##### URL：http://192.168.11.93:8111/api/visual/specialDiet/selectSickPatients

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId  | 监所编号 | String | true |
| className  | 类型名称（加餐类，病号类，清真类） | String | true |
  
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| actualNum  | 实际数量 | list |
| ┖total  | 总数 | Integer |
| ┖name  | 名称 | Double |
```json
{
    "data": {
        "month": null,
        "total": "54",
        "name": "病号类"
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```


#### 接口名称：本周食谱 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8111/api/recipes/selectRecipesByDate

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
| recipesDetailList  | 实际数量 | list |
| ┖week  | 周几 | String |
| ┖meal  | 早中晚 | String |
| ┖recipesName  | 菜品名称 | String |
| ┖ingredientsInfo  | 所需原材料 | String |
| ┖createdOn  | 创建时间 | String |
```json
{
    "data": {
        "form": {
            "id": 11865,
            "recipesDate": "2022年15周",
            "startDate": 1649606400000,
            "endDate": 1650124800000,
            "approvedBy": null,
            "approvedDate": null,
            "approvedStatus": null,
            "comments": null,
            "createdOn": 1649813506000,
            "modifiedOn": 1649813506000,
            "createdBy": 186,
            "modifiedBy": 186,
            "version": 0,
            "createdByName": "杨丹波",
            "modifiedByName": "杨丹波",
            "approvedByName": null,
            "approvedStatusStr": "--"
        },
        "recipesDetailList": [
            {
                "id": 692680,
                "recipesId": 11865,
                "week": "一",
                "meal": "早",
                "recipesName": "酱瓜",
                "ingredientsInfo": "酱瓜 0.36斤，",
                "createdOn": 1634694321000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": 186,
                "modifiedBy": 186,
                "version": 33,
                "goodsCombinationId": "1000289"
            },
            {
                "id": 692681,
                "recipesId": 11865,
                "week": "一",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634694322000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": 186,
                "modifiedBy": 186,
                "version": 33,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692682,
                "recipesId": 11865,
                "week": "一",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634694322000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": 186,
                "modifiedBy": 186,
                "version": 33,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692683,
                "recipesId": 11865,
                "week": "二",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695877000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692684,
                "recipesId": 11865,
                "week": "二",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695877000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692685,
                "recipesId": 11865,
                "week": "二",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695877000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692686,
                "recipesId": 11865,
                "week": "二",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695877000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692687,
                "recipesId": 11865,
                "week": "三",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695877000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692688,
                "recipesId": 11865,
                "week": "三",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692689,
                "recipesId": 11865,
                "week": "三",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692690,
                "recipesId": 11865,
                "week": "三",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692691,
                "recipesId": 11865,
                "week": "四",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692692,
                "recipesId": 11865,
                "week": "四",
                "meal": "早",
                "recipesName": "什锦菜",
                "ingredientsInfo": "什锦菜 0.2斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000151"
            },
            {
                "id": 692693,
                "recipesId": 11865,
                "week": "四",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692694,
                "recipesId": 11865,
                "week": "四",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692695,
                "recipesId": 11865,
                "week": "四",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692696,
                "recipesId": 11865,
                "week": "五",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695878000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692697,
                "recipesId": 11865,
                "week": "五",
                "meal": "早",
                "recipesName": "酱瓜",
                "ingredientsInfo": "酱瓜 0.36斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000289"
            },
            {
                "id": 692698,
                "recipesId": 11865,
                "week": "五",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692699,
                "recipesId": 11865,
                "week": "五",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692700,
                "recipesId": 11865,
                "week": "五",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692701,
                "recipesId": 11865,
                "week": "六",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692702,
                "recipesId": 11865,
                "week": "六",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692703,
                "recipesId": 11865,
                "week": "六",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692704,
                "recipesId": 11865,
                "week": "六",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695879000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692705,
                "recipesId": 11865,
                "week": "日",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1634695880000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692706,
                "recipesId": 11865,
                "week": "日",
                "meal": "早",
                "recipesName": "面包",
                "ingredientsInfo": "馒头 0.14个，",
                "createdOn": 1634695880000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000288"
            },
            {
                "id": 692707,
                "recipesId": 11865,
                "week": "日",
                "meal": "中",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695880000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692708,
                "recipesId": 11865,
                "week": "日",
                "meal": "晚",
                "recipesName": "米饭",
                "ingredientsInfo": "大米 0.4斤，",
                "createdOn": 1634695880000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 32,
                "goodsCombinationId": "1000128"
            },
            {
                "id": 692709,
                "recipesId": 11865,
                "week": "二",
                "meal": "早",
                "recipesName": "什锦菜",
                "ingredientsInfo": "什锦菜 0.2斤，",
                "createdOn": 1640050299000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 31,
                "goodsCombinationId": "1000151"
            },
            {
                "id": 692710,
                "recipesId": 11865,
                "week": "三",
                "meal": "早",
                "recipesName": "酱瓜",
                "ingredientsInfo": "酱瓜 0.36斤，",
                "createdOn": 1640050299000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 31,
                "goodsCombinationId": "1000289"
            },
            {
                "id": 692711,
                "recipesId": 11865,
                "week": "六",
                "meal": "早",
                "recipesName": "什锦菜",
                "ingredientsInfo": "什锦菜 0.2斤，",
                "createdOn": 1640051779000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 29,
                "goodsCombinationId": "1000151"
            },
            {
                "id": 692712,
                "recipesId": 11865,
                "week": "日",
                "meal": "早",
                "recipesName": "酱瓜",
                "ingredientsInfo": "酱瓜 0.36斤，",
                "createdOn": 1640051779000,
                "modifiedOn": 1647676031000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 29,
                "goodsCombinationId": "1000289"
            },
            {
                "id": 692713,
                "recipesId": 11865,
                "week": "一",
                "meal": "早",
                "recipesName": "馒头",
                "ingredientsInfo": "面粉 0.2斤，",
                "createdOn": 1643014318000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 19,
                "goodsCombinationId": "1000127"
            },
            {
                "id": 692714,
                "recipesId": 11865,
                "week": "一",
                "meal": "早",
                "recipesName": "稀饭",
                "ingredientsInfo": "大米 0.2斤，",
                "createdOn": 1644806674000,
                "modifiedOn": 1647676030000,
                "comments": null,
                "createdBy": null,
                "modifiedBy": null,
                "version": 12,
                "goodsCombinationId": "1000152"
            },
            {
                "id": 692715,
                "recipesId": 11865,
                "week": "一",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377244000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 3,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692716,
                "recipesId": 11865,
                "week": "二",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377244000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 3,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692717,
                "recipesId": 11865,
                "week": "三",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377244000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 3,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692718,
                "recipesId": 11865,
                "week": "四",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377244000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 3,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692719,
                "recipesId": 11865,
                "week": "五",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377639000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 2,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692720,
                "recipesId": 11865,
                "week": "六",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377639000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 2,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692721,
                "recipesId": 11865,
                "week": "日",
                "meal": "早",
                "recipesName": "鸡蛋",
                "ingredientsInfo": "鸡蛋 0.1斤，",
                "createdOn": 1646377639000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 2,
                "goodsCombinationId": "1001325"
            },
            {
                "id": 692722,
                "recipesId": 11865,
                "week": "一",
                "meal": "中",
                "recipesName": "肉片豆腐",
                "ingredientsInfo": "猪肉 0.15斤，豆腐 0.25斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1000803"
            },
            {
                "id": 692723,
                "recipesId": 11865,
                "week": "一",
                "meal": "晚",
                "recipesName": "肉片大白菜油豆腐",
                "ingredientsInfo": "猪肉 0.15斤，大白菜 0.3斤，油豆腐 0.15斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1001258"
            },
            {
                "id": 692724,
                "recipesId": 11865,
                "week": "二",
                "meal": "中",
                "recipesName": "排骨萝卜",
                "ingredientsInfo": "萝卜 0.94斤，排骨 0.11斤，色拉油 0.04斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1000290"
            },
            {
                "id": 692725,
                "recipesId": 11865,
                "week": "二",
                "meal": "晚",
                "recipesName": "肉片南瓜木耳",
                "ingredientsInfo": "猪肉 0.15斤，南瓜 0.3斤，黑木耳 0.12斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676030000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1001248"
            },
            {
                "id": 692726,
                "recipesId": 11865,
                "week": "三",
                "meal": "中",
                "recipesName": "肉片榨菜丝包心菜",
                "ingredientsInfo": "猪肉 0.15斤，榨菜丝 0.12斤，包心菜 0.35斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1001222"
            },
            {
                "id": 692727,
                "recipesId": 11865,
                "week": "三",
                "meal": "晚",
                "recipesName": "肉片花菜香干木耳",
                "ingredientsInfo": "肉片 0.15斤，花菜 0.3斤，香干 0.12斤，黑木耳 0.12斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1001346"
            },
            {
                "id": 692728,
                "recipesId": 11865,
                "week": "四",
                "meal": "中",
                "recipesName": "猪条肉大白菜粉丝",
                "ingredientsInfo": "条肉 0.2斤，大白菜 0.3斤，粉丝 0.2斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1001316"
            },
            {
                "id": 692729,
                "recipesId": 11865,
                "week": "四",
                "meal": "晚",
                "recipesName": "咸肉烧冬瓜",
                "ingredientsInfo": "咸肉 0.1斤，冬瓜 0.4斤，",
                "createdOn": 1647675671000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 1,
                "goodsCombinationId": "1000156"
            },
            {
                "id": 692730,
                "recipesId": 11865,
                "week": "五",
                "meal": "中",
                "recipesName": "肉片葫芦胡萝卜木耳",
                "ingredientsInfo": "肉片 0.15斤，葫芦 0.3斤，胡萝卜 0.12斤，黑木耳 0.15斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1001274"
            },
            {
                "id": 692731,
                "recipesId": 11865,
                "week": "五",
                "meal": "晚",
                "recipesName": "肉片胡萝卜烧包心菜",
                "ingredientsInfo": "包心菜 0.4斤，猪肉 0.1斤，胡萝卜 0.1斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1000143"
            },
            {
                "id": 692732,
                "recipesId": 11865,
                "week": "六",
                "meal": "中",
                "recipesName": "海带肉片干菜",
                "ingredientsInfo": "海带 0.3斤，猪肉 0.15斤，干菜 0.12斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1000792"
            },
            {
                "id": 692733,
                "recipesId": 11865,
                "week": "六",
                "meal": "晚",
                "recipesName": "黄豆排骨",
                "ingredientsInfo": "黄豆 3.5斤，排骨 1.5斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1000302"
            },
            {
                "id": 692734,
                "recipesId": 11865,
                "week": "日",
                "meal": "中",
                "recipesName": "肉片芹菜香干木耳",
                "ingredientsInfo": "猪肉 0.2斤，芹菜 0.3斤，香干 0.2斤，黑木耳 0.15斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1001303"
            },
            {
                "id": 692735,
                "recipesId": 11865,
                "week": "日",
                "meal": "晚",
                "recipesName": "肉片白萝卜",
                "ingredientsInfo": "猪肉 0.15斤，萝卜 0.35斤，",
                "createdOn": 1647676031000,
                "modifiedOn": 1647676031000,
                "comments": "",
                "createdBy": null,
                "modifiedBy": null,
                "version": 0,
                "goodsCombinationId": "1001278"
            }
        ]
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

#### 接口名称：消费金额 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8111/api/visual/consumptionAmount/selectConsumptionAmount

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId  | 监所编号 | String | true |
| prisonId  | 监所编号 | String | true |
  
```json
{
    "prisonHouseId":"330181111",
    "prisonId":"330181111"
}
```
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| prisonIdSums  | 看守所数据 | list |
| ┖total  | 总数 | Integer |
| ┖name  | 名称 | Double |
| ┖month  | 日期 | Double |
| prisonHouseIdSums  | 拘留所数据 | list |
| ┖total  | 总数 | Integer |
| ┖name  | 名称 | Double |
| ┖month  | 日期 | Double |
```json
{
    "data": {
        "prisonIdSums": [
            {
                "month": "2021-11",
                "total": "373.95",
                "name": null
            },
            {
                "month": "2021-12",
                "total": "326.22",
                "name": null
            },
            {
                "month": "2022-01",
                "total": "303.16",
                "name": null
            },
            {
                "month": "2022-02",
                "total": "230.72",
                "name": null
            },
            {
                "month": "2022-03",
                "total": "152.65",
                "name": null
            },
            {
                "month": "2022-04",
                "total": "1064.0000",
                "name": null
            }
        ],
        "prisonHouseIdSums": [
            {
                "month": "2021-11",
                "total": "0.00",
                "name": null
            },
            {
                "month": "2021-12",
                "total": "0.00",
                "name": null
            },
            {
                "month": "2022-01",
                "total": "0.00",
                "name": null
            },
            {
                "month": "2022-02",
                "total": "0.00",
                "name": null
            },
            {
                "month": "2022-03",
                "total": "0.00",
                "name": null
            },
            {
                "month": "2022-04",
                "total": "0.0000",
                "name": null
            }
        ],
        "sum": "300.0"
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

#### 接口名称：伙房类别消耗分析 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8111/api/visual/kitchenType/selectKitchenType

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId  | 监所编号 | String | true |
  
```json
{
    "prisonHouseId":"330181111"
}
```
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| maxNum  | 最大值数据 | list |
| ┖total  | 总数 | Double |
| ┖name  | 名称 | String |
| ┖minNum  | 最小数 | Double |
| ┖maxNum  | 最大值 | Double |
| minNum  | 最小值数据 | list |
| ┖total  | 总数 | Double |
| ┖name  | 名称 | String |
| ┖minNum  | 最小数 | Double |
| ┖maxNum  | 最大值 | Double |
| actualNum  | 实际数据 | list |
| ┖total  | 总数 | Double |
| ┖name  | 名称 | String |
| ┖minNum  | 最小数 | Double |
| ┖maxNum  | 最大值 | Double |
```json
{
    "data": {
        "maxNum": [
            {
                "total": "1.00",
                "name": "蛋鱼",
                "minNum": "0.5",
                "maxNum": "0.7"
            },
            {
                "total": "1.00",
                "name": "豆制品",
                "minNum": "0.5",
                "maxNum": "0.7"
            },
            {
                "total": "1.00",
                "name": "果蔬",
                "minNum": "8.0",
                "maxNum": "12.0"
            },
            {
                "total": "1.00",
                "name": "粮食",
                "minNum": "7.5",
                "maxNum": "10.0"
            },
            {
                "total": "1.00",
                "name": "食油",
                "minNum": "0.35",
                "maxNum": "0.5"
            },
            {
                "total": "1.00",
                "name": "肉食",
                "minNum": "0.7",
                "maxNum": "1.2"
            }
        ],
        "minNum": [
            {
                "total": "0.71",
                "name": "蛋鱼",
                "minNum": "0.7",
                "maxNum": "0.5"
            },
            {
                "total": "0.71",
                "name": "豆制品",
                "minNum": "0.7",
                "maxNum": "0.5"
            },
            {
                "total": "0.67",
                "name": "果蔬",
                "minNum": "12.0",
                "maxNum": "8.0"
            },
            {
                "total": "0.75",
                "name": "粮食",
                "minNum": "10.0",
                "maxNum": "7.5"
            },
            {
                "total": "0.70",
                "name": "食油",
                "minNum": "0.5",
                "maxNum": "0.35"
            },
            {
                "total": "0.58",
                "name": "肉食",
                "minNum": "1.2",
                "maxNum": "0.7"
            }
        ],
        "actualNum": [
            {
                "total": "1.00",
                "name": "蛋鱼",
                "minNum": "0.5",
                "maxNum": "0.7"
            },
            {
                "total": "51.03",
                "name": "豆制品",
                "minNum": "0.5",
                "maxNum": "0.7"
            },
            {
                "total": "0.63",
                "name": "果蔬",
                "minNum": "8.0",
                "maxNum": "12.0"
            },
            {
                "total": "0.76",
                "name": "粮食",
                "minNum": "7.5",
                "maxNum": "10.0"
            },
            {
                "total": "0.00",
                "name": "食油",
                "minNum": "0.35",
                "maxNum": "0.5"
            },
            {
                "total": "14.09",
                "name": "肉食",
                "minNum": "0.7",
                "maxNum": "1.2"
            }
        ]
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```

#### 接口名称：特殊饮食 下钻

#### 请求方式：POST

##### URL：http://192.168.11.93:8111/api/visual/specialDiet/selectSpecialDiet

##### 请求参数：application/json
|  参数   | 名称  |  类型  |  必选  |
|  :----  | :----  | :---- |  :---- | 
| prisonHouseId  | 监所编号 | String | true |
  
```json
{
    "prisonHouseId":"330181111"
}
```
##### 返回参数：
|  参数   | 名称  |  类型  |
|  :----  | :----  | :---- |
| kanshou  | 看守所数据 | list |
| ┖specialDietMap  | 类别 | List |
| ┖┖ name  | 名称 | String |
| ┖┖ specialDietSumList  | 数据集合 | List |
| ┖┖┖ month  | 日期 | Double |
| ┖┖┖ total  | 名称 | Double |
| ┖┖┖ name  | 数量 | String |
```json
{
    "data": {
        "juliu": {
            "specialDietMap": null,
            "specialDietMap2": null,
            "specialDietMap3": null
        },
        "kanshou": {
            "specialDietMap": {
                "name": "清真类",
                "specialDietSumList": [
                    {
                        "month": "2021-11",
                        "total": "0",
                        "name": null
                    },
                    {
                        "month": "2021-12",
                        "total": "0",
                        "name": null
                    },
                    {
                        "month": "2022-01",
                        "total": "0",
                        "name": null
                    },
                    {
                        "month": "2022-02",
                        "total": "0",
                        "name": null
                    },
                    {
                        "month": "2022-03",
                        "total": "0",
                        "name": null
                    },
                    {
                        "month": "2022-04",
                        "total": "0",
                        "name": null
                    }
                ]
            },
            "specialDietMap2": {
                "name": "病号类",
                "specialDietSumList": [
                    {
                        "month": "2021-11",
                        "total": "4",
                        "name": "病号类"
                    },
                    {
                        "month": "2021-12",
                        "total": "9",
                        "name": "病号类"
                    },
                    {
                        "month": "2022-01",
                        "total": "7",
                        "name": "病号类"
                    },
                    {
                        "month": "2022-02",
                        "total": "6",
                        "name": "病号类"
                    },
                    {
                        "month": "2022-03",
                        "total": "9",
                        "name": "病号类"
                    },
                    {
                        "month": "2022-04",
                        "total": "0",
                        "name": null
                    }
                ]
            },
            "specialDietMap3": null
        }
    },
    "code": 0,
    "error": "SUCCESS",
    "msg": "成功"
}
```