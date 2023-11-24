# Tool

SDK内的MysBotSDK.Tool命名空间，一共有三个类[FileHandle](#FileHandle)，[Logger](#Logger)，[Timer](#Timer)

## FileHandle

FileHandle类，用于存储与读取配置文件等,内含两个方法 SaveDicString 与 ReadAsDicString

只是简单的储存json配置信息，一个键对应一个值

- Dictionary<string,string> SaveDicString(string path, Dictionary<string, string> dic)

  用于存储文件，path为存储地址，dic则是储存的配置文件字典，返回储存的配置文件字典

  若文件不存在则创建文件

- Dictionary<string,string> ReadAsDicString(string path)

  用于读取文件，path为存储地址，返回读取到的字典文件

  若文件不存在则创建文件

## Logger

Logger类，用于输出日志文件以及存储输出日志至./Log/yy-mm-dd.txt文件内，内含四个方法 Debug , Log , Warning , Error 与一个枚举 loggerLevel

- loggerLevel

  控制输出控制台日志的类型，分为Debug,Log,Warning,Error,若该项设置Debug，则会输出Debug,Log,Warning,Error类型，若设置Log则会输出Log,Warning,Error类型，Warning与Error同理。尽管不会输出到控制台，但仍会输入日志文件

- string Debug(string msg)

  用于输出Debug内容，返回 "[DEBUG] {msg}\n"

- string Log(string msg)

  用于输出Log内容，返回 "[Log] {msg}\n"

- string LogWarning(string msg)

  用于输出Warning内容，返回 "[WARNING] {msg}\n"

- string LogError(string msg)

  用于输出Error内容，返回 "[ERROR] {msg}\n"

## Timer

Timer类，用于定时完成任务，内含一个方法 Register

- void Register(string name, System.Timers.ElapsedEventHandler eventHandle, int hour, int minute)

  用于注册定时器事件，name为事件名称，eventHandle为事件，hour与minute为事件触发时间，若要不同时间触发同一时间...再注册一遍即可