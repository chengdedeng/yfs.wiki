![REST API](https://raw.githubusercontent.com/wiki/chengdedeng/yfs/api.png)

# Response Model
**Rest Result** {                              
  `code (integer, optional)`,     
  `value (object, optional)`    
}

**code**
* 200:`Success`
* 202:`Accepted`
* 403:`Forbidden`
* 500:`Internal Server Error`


# /api/file/{qos}
### 说明
**文件上传接口**
### Http Method
**POST**
### Parameters
* **file**:`需要上传的文件`
* **qos**:`用户上传文件期望的质量保证，即成功保存该文件的服务器数量，该参数大于等于1小于等于group中node个数。也就是说接口会阻塞等待文件同步，当该文件同步完成节点数，达到用户要求的节点个数时，才会告诉用户成功。为了防止资源长时间占用，yfs设置了最大的等待时间qos_max_time，如果等待时间达到用户要求，也会立刻返回。`

### Response
* code:`200，上传成功，达到用户要求的QOS。`
* code:`202，上传成功，没有达到要求的QOS。`
* value:`文件相对路径，格式为：{greoup}/{partition}/{name}`


# /admin/{group}/resync/{node}
### 说明
**group中节点磁盘损坏或者文件数据丢失，文件重新同步接口**
### Http Method
**PATCH**
### Parameters
* **group**:`node所在group`
* **node**:`node id`

### Response
* code:`200，全部成功`
* code:`202，部分成功`
* value:`202时，返回同步失败的文件ID`

# /admin/{group}/resync/{node}/{partition}/{name}
### 说明
**在node上同步单个文件**
### Http Method
**PATCH**
### Parameters
* **group**:`node所在group`
* **node**:`node id`
* **partition**:`文件所在的分区`
* **name**:`文件名称`

### Response
* code:`200，全部成功`
* code:`202，部分成功`
* value:`202时，返回同步失败的文件ID`


# /{group}/{partition}/{name}
### 说明
**获取/删除指定文件**
### Http Method
**GET**/**DELETE**

# /{group}/metadata  /{group}/metadata/{partition}/{name}
### 说明
**获取文件元数据**
### HTTP Method
**GET**
