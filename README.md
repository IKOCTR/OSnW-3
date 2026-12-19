# Лабораторная #3
Выполнил: Шмаль Константин Иванович ИЭ-25

<div align="center">
  
  # 1. Управление пакетами:
  <p> o	Настроил файл /etc/apt/sources.list для использования официальных и зеркальных репозиториев Debian. </p>
  <p> o	Создал и запустил bash-скрипт, который устанавливает следующие пакеты: </p>
  <p><strong>vim, curl, net-tools, apache2</strong></p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_1.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_3.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_2.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_4.png" />

  
  # 2. Работа с системными сервисами:
  <p> o	Настроил автозапуск Apache и SSH при старте системы. </p>
  <p> o	Использовал команды <strong> systemctl </strong> для включения, отключения и проверки статуса сервисов. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_5.png" />
  
  <p> o	Настройте ежедневный перезапуск Apache с использованием cron. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_14.png" />
  <!-- <div display="flex">
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_4.png" />
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_5.png" />
  </div> -->
  
  # 3. Конфигурация сети:
  <p> o	Изучил файл /etc/network/interfaces и настроил параметры сети. </p>
  <p> o	Настроил статический IP-адрес для виртуальной машины. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_7.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_8.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_9.png" />
  <p> o	Проверил сетевую конфигурацию с использованием команд <strong> ifconfig, ip, ping. </strong></p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_15.png" />
  
  # 4. Диагностика сетевых проблем:
  <p> o	Использовал команды <strong> traceroute, netstat, ss </strong> для диагностики сетевых проблем. </p>
  <p> [traceroute] - Показывает весь путь, который проходят пакеты данных от ВМ до конечного сервера и время задержки на каждом узле. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_10.png" />
  <p> [netstat] - Показывает активные сетевые подключения, открытые порты и программы, которые их слушают. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_11.png" />
  <p> [ss] - Делает то же самое, что и netstat </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_12.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_13.png" />
</div>
