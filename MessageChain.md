# MessageChain

消息链，仅使用MessageSender.SendText()时需要用到

共有九种方法
- Text("")插入一段文本
  - Text("",Entity_Detail.Font_Sytle)插入一段带字符样式的文本
- At(villa_id,uid)@At指定用户
- AtAll()@At所有人 !!!注意At与AtAll不能同时使用 
- Url_Link(string url, bool requires_bot_access_token = false, string highlight_text = "")插入一段url
- Quote(message_id,send_time)引用消息
  - Quote(SendMessageReceiver sendMessageReceiver) 引用消息
- Room_Link(villa_id,room_id)插入一段#跳转房间,
- Font_Style(start_index, length, Entity_Detail.Font_Style)自定义字符样式的区域
- ButtonComponent(Component_Size component_Size, List<Component_Group> component_Group)增添按钮组件
- Image(string url, PicContentInfo.Size size = null!, int file_size = 0) 在文本中插入图片

## !
字符样式可以通过逻辑或让同一段文字添加不同的样式(eg. ```Font_Style(0, 1, Entity_Detail.Font_Style.bold|Entity_Detail.Font_Style.italic)```)