# MessageChain

消息链，仅使用MessageSender.SendText()时需要用到

共有六种方法
- Text("")插入一段文本
- At(villa_id,uid)@At指定用户
- AtAll()@At所有人 !!!注意At与AtAll不能同时使用 
- Url_Link("")插入一段url
- Quote(message_id,send_time)引用消息
- Room_Link(villa_id,room_id)插入一段#跳转房间,