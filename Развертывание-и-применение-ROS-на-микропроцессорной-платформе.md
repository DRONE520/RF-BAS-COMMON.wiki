# 1. Введение

[ROS](https://docs.ros.org/) — предоставляет библиотеки и инструменты с открытым исходным кодом, которые помогают разработчикам программного обеспечения создавать приложения для роботов. ROS представляет собой набор программных фреймворков для разработки программного обеспечения для роботов, она предлагает услуги, предназначенные для работы с компьютерными кластерами. Эти услуги включают реализацию часто используемых функций, обмен сообщениями между процессами и управление пакетами.

Ноды. ROS-нода представляет собой специализированный процесс, который взаимодействует с другими нодами. Ноды играют ключевую роль в программировании ROS, так как основная часть клиентского кода ROS состоит из нодов, которые выполняют действия на основе информации, полученной от других нодов. Они также могут отправлять данные другим нодам или обрабатывать запросы на выполнение действий через ROS-топики и ROS-сервисы.

Топики. Топик – это именованная шина данных, по которой ноды отправляют и получают сообщения. Чтобы отправлять сообщения в произвольный топик, топик должен опубликовать сообщение в этом топике, а чтобы получать сообщения, он должен подписаться на этот топик. Модель «публикация/подписка» характеризуется анонимностью: ни один нодов не имеет информации о том, какие ноды отправляют или получают сообщения по определенному топику, а лишь знают, что он сам отправляет или получает сообщения по этому топику. Типы сообщений, передаваемых в рамках топиков, могут варьироваться и определяться пользователем. Содержимое этих сообщений может включать данные с датчиков, команды для управления двигателями, информацию о состоянии, команды для исполнительных механизмов или любые другие данные.

Имена. Каждый топик, сервис или параметр обладает уникальным именем для своей идентификации. ROS-имя представляет собой иерархическую структуру, в которой символ / служит разделителем, подобно именам в файловой системе.

Одним из достоинств использования ROS является возможность распределения нодов между несколькими компьютерами в сети. Например, нода, отвечающая за распознавание объектов на изображении, можно запустить на более производительном компьютере, в то время как нода, управляющая модулем, можно разместить непосредственно на NanoPi NEO.

|![bandicam-2025-03-11-21-44-16-495_1](https://github.com/user-attachments/assets/40fa6c43-b219-465f-ac40-02d4b2f80eed)|
|------------------------|
|Рис. 1. Взаимодействие нод друг с другом|

# 2. Платформа
## 2.1 Аппаратная платформа

[NanoPi NEO](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_NEO) (256Mb) — это одноплатный компьютер, разработанный компанией FriendlyARM на базе процессора Allwinner H3. Он оснащён четырьмя вычислительными ядрами Cortex A7 с тактовой частотой до 1,2 ГГц и работает под управлением операционной системы Ubuntu. Устройство имеет 256 МБ оперативной памяти DDR3 и поддерживает карты памяти microSD ёмкостью до 64 гигабайт. На верхней части платы расположены порты Ethernet, USB Type-A и microUSB (для питания DC 5V / 2A), а также слот для microSD. 
 
|![image](https://github.com/user-attachments/assets/f5cf7a12-0e4e-446d-b480-f43f867d7d50)|
|------------------------|
|Рис. 2. NanoPi NEO|

## 2.2 Программная платформа

### Установка операционной системы Ubuntu
Для того чтобы использовать ROS на NanoPi необходимо установить операционную систему. В нашем случае был использован образ для процессоров ARM [Ubuntu 20.04.6 LTS](https://download.friendlyelec.com/NanoPiNEO). Надо записать образ ОС на microSD карту и вставить карту в слот для microSD. 

|![PI](https://github.com/user-attachments/assets/d7780019-29a4-4178-8980-09049aceeb9e)|
|------------------------|
|Рис. 3. Установленная Ubuntu 20.04.6 LTS на NanoPi|

После нужно подключиться к NanoPi по сети с помощью сетевого сканера.
```
sudo apt install nmap
nmap -sn 192.168.1.0/24
ssh pi@192.168.1.**
```

Обновить индекс пакетов APT и обновить систему
```
sudo apt update
sudo apt upgrade
```

Для компиляции базового программного обеспечения, написанного на C и C++
```
sudo apt-get update
sudo apt-get install build-essential
```

Установка [CMake](https://cmake.org/) на Ubuntu
```
sudo apt install cmake
```
### [Установка ROS](https://wiki.ros.org/Installation/Ubuntu).

Настройте свой список источников.
Настройте свой компьютер на прием программного обеспечения от packages.ros.org.
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

Настройте свои ключи
```
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

Установка
```
sudo apt install ros-noetic-desktop
```

Настройка среды
Вы должны запускать этот скрипт в каждом терминале bash, в котором вы используете ROS.
```
source /opt/ros/noetic/setup.bash
```
```
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
Зависимости для построения пакетов
На данный момент вы установили все необходимое для запуска основных пакетов ROS. Для создания собственных рабочих пространств ROS и управления ими существуют различные инструменты и требования, которые распространяются отдельно. Например, [rosinstall](https://wiki.ros.org/rosinstall) - это часто используемый инструмент командной строки, который позволяет вам легко загружать множество исходных текстов для пакетов ROS с помощью одной команды.

Чтобы установить этот инструмент и другие зависимости для создания пакетов ROS, запустите:
```
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```

# 3. Развертывание ROS
Во время установки ROS вы увидите, что вам будет предложено использовать исходный код одного из нескольких файлов setup. * sh или даже добавить этот "исходный код" в сценарий запуска вашей оболочки. Это необходимо, потому что ROS опирается на концепцию объединения пространств с использованием среды shell. Это упрощает разработку с использованием разных версий ROS или разных наборов пакетов.

Если у вас возникли проблемы с поиском или использованием пакетов ROS, убедитесь, что ваша среда настроена правильно. Хороший способ проверить это — убедиться, что [переменные среды](https://wiki.ros.org/ROS/EnvironmentVariables), такие как [ROS_ROOT](https://wiki.ros.org/ROS/EnvironmentVariables#ROS_ROOT) и [ROS_PACKAGE_PATH](https://wiki.ros.org/ROS/EnvironmentVariables#ROS_PACKAGE_PATH), заданы:
```
printenv | grep ROS
```
Создайте рабочее пространство ROS
Давайте создадим [рабочее пространство catkin](https://wiki.ros.org/catkin/workspaces):
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```
Команда [catkin_make](https://wiki.ros.org/catkin/commands/catkin_make) — это удобный инструмент для работы с рабочими пространствами catkin. При первом запуске в вашем рабочем пространстве она создаст ссылку CMakeLists.txt в папке 'src'.

Навигация по файловой системе ROS
Предварительные условия
В этом руководстве мы рассмотрим пакет ros-tutorials. Пожалуйста, установите его с помощью
```
sudo apt-get install ros-noetic-ros-tutorials
```
Инструменты файловой системы
Код распределён по многим пакетам ROS. Навигация с помощью инструментов командной строки, таких как ls и cd, может быть очень утомительной, поэтому ROS предоставляет вспомогательные инструменты.


Использование [rospack](https://wiki.ros.org/rospack)
rospack позволяет получать информацию о пакетах. В этом руководстве мы рассмотрим только опцию find, которая возвращает путь к пакету.

Использование:
```
rospack find [package_name]
rospack find roscpp
```
вернулся бы: /opt/ros/kinetic/share/roscpp

Использование roscd
[roscd](https://wiki.ros.org/rosbash#roscd) является частью пакета [rosbash](https://wiki.ros.org/rosbash). Он позволяет напрямую переходить из каталога ([cd](http://ss64.com/bash/cd.html)) в пакет или стек. 
```
roscd <package-or-stack>[/subdir]
roscd roscpp
```
Теперь давайте выведем рабочий каталог с помощью команды [pwd](http://ss64.com/bash/pwd.html) в Unix:
```
pwd
```
roscd log перенаправит вас в папку, где ROS хранит файлы журналов. Обратите внимание, что если вы ещё не запускали программы ROS, то получите сообщение об ошибке, что такой папки ещё нет.

Если вы уже запускали какую-либо программу ROS раньше, попробуйте:
```
roscd log
```
[rosls](https://wiki.ros.org/rosbash#rosls) является частью пакета [rosbash](https://wiki.ros.org/rosbash). Он позволяет выполнять [ls](http://ss64.com/bash/ls.html) непосредственно в пакете по имени, а не по абсолютному пути.
```
rosls <package-or-stack>[/subdir]
rosls roscpp_tutorials
```
```
Создание пакета catkin
В этом руководстве показано, как использовать скрипт [catkin_create_pkg](https://wiki.ros.org/catkin/commands/catkin_create_pkg) для создания нового пакета catkin и что можно с ним делать после создания.

Сначала перейдите в каталог исходного кода рабочей среды catkin, которую вы создали в [руководстве по созданию рабочей среды для catkin](https://wiki.ros.org/catkin/Tutorials/create_a_workspace):
```
You should have created this in the Creating a Workspace Tutorial
cd ~/catkin_ws/src
```
Теперь используйте скрипт catkin_create_pkg, чтобы создать новый пакет под названием «beginner_tutorials», который зависит от std_msgs, roscpp и rospy:
```
catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```
Это создаст папку beginner_tutorials, которая содержит [package.xml](https://wiki.ros.org/catkin/package.xml) и [CMakeLists.txt](https://wiki.ros.org/catkin/CMakeLists.txt), частично заполненные информацией, которую вы предоставили catkin_create_pkg.

catkin_create_pkg требует, чтобы вы указали имя_пакета и, при необходимости, список зависимостей, от которых зависит этот пакет:
```
This is an example, do not try to run this
catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```
catkin_create_pkg также имеет более продвинутые функции, которые описаны в [catkin/commands/catkin_create_pkg](https://wiki.ros.org/catkin/commands/catkin_create_pkg).
```
Создание рабочей области catkin и поиск установочного файла
Теперь вам нужно собрать пакеты в рабочей области catkin:
```
cd ~/catkin_ws
catkin_make
```
После создания рабочей среды в подпапке devel была создана аналогичная структура, которую вы обычно находите в /opt/ros/$ROSDISTRO_NAME.

Чтобы добавить рабочее пространство в среду ROS, вам нужно использовать сгенерированный установочный файл:
```
. ~/catkin_ws/devel/setup.bash
```
зависимости от пакетов

Зависимости первого порядка
При использовании [catkin_create_pkg](https://wiki.ros.org/catkin/commands/catkin_create_pkg) ранее было предоставлено несколько зависимостей пакетов. Эти зависимости первого порядка теперь можно просмотреть с помощью инструмента rospack.
```
rospack depends1 beginner_tutorials 
```
```
roscpp
rospy
std_msgs
```
Как видите, rospack перечисляет те же зависимости, которые использовались в качестве аргументов при запуске catkin_create_pkg. Эти зависимости для пакета хранятся в файле package.xml:

```
roscd beginner_tutorials
cat package.xml
```
```
<package format="2">
...
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>roscpp</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
...
</package>
```


# 4. Примеры создания нод ROS


«Ноды» — это термин ROS для обозначения исполняемого файла, подключённого к сети ROS. Здесь мы создадим узел-издатель («говорящий»), который будет постоянно транслировать сообщения.

Измените каталоги в пакете beginner_tutorials, который вы создали в рабочей среде catkin в предыдущих руководствах:
```
roscd beginner_tutorials
```
Создайте каталог src в каталоге пакета beginner_tutorials:
```
mkdir -p src
```
Этот каталог будет содержать любые исходные файлы для нашего пакета beginner_tutorials.
Создайте файл src/talker.cpp в пакете beginner_tutorials и вставьте в него следующее:
Создайте файл src/listener.cpp в пакете beginner_tutorials и вставьте в него следующее:

Создание ваших узлов
В предыдущем руководстве вы использовали [catkin_create_pkg](https://wiki.ros.org/catkin/commands/catkin_create_pkg), который создал для вас файлы [package.xml](https://wiki.ros.org/catkin/package_manifest) и [CMakeLists.txt](https://wiki.ros.org/catkin/CMakeLists.txt).

Сгенерированный [CMakeLists.txt](https://wiki.ros.org/catkin/CMakeLists.txt) должен выглядеть следующим образом (с изменениями, внесёнными в соответствии с руководством [«Создание Msgs и Srvs»](https://wiki.ros.org/ROS/Tutorials/CreatingMsgAndSrv), и удалением неиспользуемых комментариев и примеров). Не беспокойтесь об изменении примеров с комментариями (#), просто добавьте эти несколько строк в конец вашего файла [CMakeLists.txt](https://wiki.ros.org/catkin/CMakeLists.txt):
```
add_executable(talker src/talker.cpp)
target_link_libraries(talker ${catkin_LIBRARIES})
add_dependencies(talker beginner_tutorials_generate_messages_cpp)

add_executable(listener src/listener.cpp)
target_link_libraries(listener ${catkin_LIBRARIES})
add_dependencies(listener beginner_tutorials_generate_messages_cpp)
```
Теперь запускай catkin_make:
```
In your catkin workspace
cd ~/catkin_ws
catkin_make  
```

|![Снимок экрана от 2025-03-05 13-39-23](https://github.com/user-attachments/assets/3c27f9f9-55a8-46e6-9cd0-1c5a74529f5e)|
|------------------------|
|Рис. 5. Сборка ноды|

# 5. Пример применения нод ROS

roscore - это первое, что вы должны запустить при использовании ROS.


```
roscore
```
|![Снимок экрана от 2025-03-05 13-39-46](https://github.com/user-attachments/assets/615bbfd9-f13d-4bca-8eab-9b4a532d1bd1)|
|------------------------|
|Рис. 5. Запуск ноды roscore|

rosnode отображает информацию об узлах ROS, которые запущены в данный момент. Команда rosnode list выводит список этих активных узлов.:
```
rosnode list
```

rosrun позволяет использовать имя пакета для непосредственного запуска узла внутри пакета (без необходимости знать путь к пакету).
В новом терминале:
```
rosrun [package_name] [node_name]
```
Если вы используете catkin, убедитесь, что вы запустили файл setup.sh в своём рабочем пространстве после вызова catkin_make, но до того, как попытаетесь использовать свои приложения:
Publisher:
```
In your catkin workspace
cd ~/catkin_ws
source ./devel/setup.bash
```
```
rosrun beginner_tutorials talker
```
Subscriber:
```
rosrun beginner_tutorials listener
```
при rosnode list вы увидите что-то похожее на:
```
/rosout
/talker
/listener
```
|![Снимок экрана от 2025-03-05 13-52-17](https://github.com/user-attachments/assets/f88e52c9-2007-490b-8e0e-c6d33b978f8f)|
|------------------------|
|Рис. 6. Пример использования нод. Слева - talker. Справа - listener.|

# 6. Заключение
На этом этапе обучения новичков вы должны понимать основные концепции ROS.

Если у вас есть робот, работающий на ROS, вы можете использовать это понимание, чтобы составить список тем, на которые робот публикует и подписывается, определить сообщения, которые потребляются этими темами, а затем написать собственные ноды, которые обрабатывают данные датчиков и действуют в реальном времени.