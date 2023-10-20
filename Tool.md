# Tool

SDK内的MysBotSDK.Tool命名空间

## FileHandle

FileHandle类，用于存储与读取配置文件等,内含两个方法 SaveDicString 与 ReadAsDicString

- Dictionary<string,string> SaveDicString(string path, Dictionary<string, string> dic)

  用于存储文件，path为存储地址，dic则是储存的配置文件字典，返回储存的配置文件字典

- Dictionary<string,string> ReadAsDicString(string path)

  用于读取文件，path为存储地址，返回读取到的字典文件

## Logger

Logger类，用于输出日志文件以及存储输出日志至./Log/yy-mm-dd.txt文件内，内含四个方法 Debug , Log , Warning , Error

- string Debug(string msg)

  用于输出Debug内容，返回 "[DEBUG] {msg}\n"

- string Log(string msg)

  用于输出Log内容，返回 "[Log] {msg}\n"

- string LogWarning(string msg)

  用于输出Warning内容，返回 "[WARNING] {msg}\n"

- string LogError(string msg)

  用于输出Error内容，返回 "[ERROR] {msg}\n"

## Timer