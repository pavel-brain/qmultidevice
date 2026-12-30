# Загрузка
```
$ git clone https://github.com/pavel-brain/qmultidevice.git
```

# Для Windows все должно "запускаться из коробки"

# Для Ubuntu:  
### Для запуска приложения необходимо установить пакеты:  

> В ubuntu 22 возможно надо будет добавить репозиторий:  
```$ sudo add-apt-repository universe```
### 
```
$ sudo apt update
```
Базовые библиотеки Qt (видимо подтягивают всё остальное):
```
$ sudo apt install libqt5widgets5
```

Библиотека QSerialPort:
```
$ sudo apt install libqt5serialport5-dev
```

Добавить пользователя в группу пользования tty устройствами: 
```
$ sudo usermod -aG dialout $USER
```

> В Ubuntu 22 переходник CH340 перехватывается службой **brltty**, удалите её:  
``` $ sudo apt remove brltty ``` 

После всех манипуляций (в частности добавления пользователя в 
группу dialout) необходимо перезагрузить систему

### Вычистить всё установленное Qt:
```
$ sudo apt purge qt5* qt6* libqt5* libqt6* qtcreator* -y
$ sudo apt autoremove -y
$ sudo apt clean
```


