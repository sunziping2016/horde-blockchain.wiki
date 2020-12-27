客户端client节点可访问的API如下:

### GET /api/ws/



### POST /api/transaction/submit/

Body要求数据如下:
```
{
    "result": {
        "hash": 新建区块hash值,
        "endorser": 背书节点id,
        "signature": 签名结果,
        "timestamp": 时间戳,
        "mutation": [{
            "hash": 交易变动哈希,
            "account": 账户名,
            "prev_account_state": 上一版本账户信息,
            "next_account_state": 新账户信息
        }]
    }
}
```
请求成功后, 将发送的新的区块信息保存在数据库中

### POST /api/transaction/transfer-money/

输出格式同'submit'的输入格式.

### GET /api/connections/

返回所有背书节点和排序节点的拓扑结构
```
{
    "result": {
        nodeid: {
            "config": 节点配置字典
            "connections": 节点主动连接的节点的列表
        }
    }
}
```

### GET /api/{peer}/connections/

返回`peer`节点的主动连接的节点
```
{
    "result": {
            "config": 节点配置字典
            "connections": 节点主动连接的节点的列表
    }
}
```

### GET /api/{peer}/accounts

返回`peer`节点中存储的账户信息
```
{
    "result": 
        "data": [{
            "account": 账户名,
            "version": 版本号,
            "value": 金额
        }],
        "total": 账户 
}
```

### GET /api/{peer}/blockchains

返回`peer`节点中存储的区块信息
```
{
    "result": [{
        "hash": 区块的哈希值,
        "number": 区块编号
    }]
}
```

### GET /api/{peer}/blockchains/{number}

返回`peer`节点中第`number`个区块的详细信息
```
{
    "result": {
        "hash": 区块的哈希值,
        "prev_hash": 上一个区块的哈希值, 
        "timestamp": 时间戳, 
        "number": 区块编号,
        "transactions": 区块交易信息列表
    }
}
```

如果节点为admin节点, 则还可以使用以下API发行新的部落币:

### POST /api/transaction/make-money

Body要求数据如下:
```
{
    "endorser": 背书节点id,
    "amount": 新发行部落币数
}
```

背书节点返回新区块信息, 格式同submit api的Body格式