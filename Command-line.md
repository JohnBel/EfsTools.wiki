# Параметры командной строки

EfsTools.exe <команда> [параметры команды]

### Список команд
  
***targetInfo***
Получение информации о подключенном устройстве.

Пример: EfsTools.exe targetInfo

***efsInfo***
Получение информации о файловой системе EFS в устройстве

Пример: EfsTools.exe efsInfo

***readFile***
Чтение файла с утройства на компьютер

Пример: EfsTools.exe readFile -i /safe/test/efs -o c:\temp\efs

***writeFile***
Запись файла с компьютера на утройство

Пример: EfsTools.exe writeFile -i c:\temp\efs -o /safe/test/efs

***renameFile***
Переименовать файл на устройстве

Пример: EfsTools.exe renameFile -p /safe/test/efs -n /safe/test/efs2


***deleteFile***
Удалить файл на устройстве

Пример: EfsTools.exe deleteFile -p /safe/test/efs

***createDirectory***
Создать каталог на устройстве

Пример: EfsTools.exe createDirectory -p /safe/test/efs


***deleteDirectory***
Удалить каталог на устройстве

Пример: EfsTools.exe deleteDirectory -p /safe/test/efs


***listDirectory***
Получить список файлов и каталогов 

Пример: EfsTools.exe listDirectory -p /safe/test/efs -r

***downloadDirectory***
Загрузить каталог с устройства на компьютер

Пример: EfsTools.exe downloadDirectory -i / -o c:\backup\efs


***uploadDirectory***
Загрузить каталог c компьютера на устройство

Пример: EfsTools.exe uploadDirectory -i c:\backup\efs -o /


***getModemConfig***
Сгенерировать конфигурацию модема используя устройство или каталог (параметр -i) с EFS-структурой

Пример: EfsTools.exe getModemConfig -i .\backup -p .\items_backup.json 
EfsTools.exe getModemConfig -p .\items_phone.json 


***setModemConfig***
Установить конфигурацию модема в устройстве или сгененировать EFS-структуру в каталоге (параметр -o)

Пример: EfsTools.exe setModemConfig -p .\items.json -o .\efs
EfsTools.exe setModemConfig -p .\items_for_phone.json


***extractMbn***
Распаковать содержимое MBN (Modem configuration BiNary) файла в указанную директорию

Пример: EfsTools.exe extractMbn -i mcfg_sw.mbn -p mcfg
  
  
***help***
Показать справку о команде

Пример: EfsTools.exe help createDirectory

***version***
Отобразить версию программы

Пример: EfsTools.exe version