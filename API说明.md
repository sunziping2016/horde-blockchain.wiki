客户端节点可访问的API如下:

## GET /api/ws/

## POST /api/transaction/transfer-money/

## POST /api/transaction/submit/

## GET /api/connections/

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

## GET /api/{peer}/connections/

返回`peer`节点的主动连接的节点
```
{
    "result": {
            "config": 节点配置字典
            "connections": 节点主动连接的节点的列表
    }
}
```

## GET /api/{peer}/accounts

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

## GET /api/{peer}/blockchains

返回`peer`节点中存储的区块信息
```
{
    "result": [{
        "hash": 区块的哈希值,
        "number": 区块编号
    }]
}
```

## GET /api/{peer}/blockchains/{number}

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