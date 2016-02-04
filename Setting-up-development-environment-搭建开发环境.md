## Set up MongoDB locally 在本地搭建 MongoDB
将 `export/dump` 目录下的文件导入 MongoDB:

在 `export` 目录下执行：
```
mongorestore -h dbhost -d foochowidioms
```

Tip: 在本地可以用 MongoChef 编辑数据库。

## Set up API Server locally 在本地搭建 API 服务器
API 服务器位于 ```server\api_server.py```

###Dependencies 依赖：
- Python 3
- Flask
- pyMongo

直接执行```python api_server.py```即可。