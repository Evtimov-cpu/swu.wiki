# netsh advfirewall show allprofiles

![firewall_profiles](https://github.com/Evtimov-cpu/swu/assets/119589756/d9b706f6-aa3c-4e1c-bc11-c7285bb8acbb)

* Контекстът на командния ред netsh advfirewall firewall е наличен в Windows Server 2012 R2. Този контекст предоставя функционалността за управление на поведението на защитната стена на Windows, която се предоставяше от контекста netsh firewall firewall.
* Този контекст осигурява и функционалност за по-прецизен контрол на правилата на защитната стена. Тези правила включват следните настройки за всеки профил:
Домейн
Частна
Публичен
* Контекстът на командния ред netsh firewall може да бъде премахнат в някоя от следващите версии на операционната система Windows. Препоръчваме ви да използвате контекста на защитната стена netsh advfirewall, за да контролирате поведението на защитната стена._

## Пример 

<html>
<body>
<!--StartFragment-->

Стара команда | Нова команда
-- | --
netsh firewall add allowedprogram C:\MyApp\MyApp.exe "My Application" ENABLE | netsh advfirewall firewall add rule name="My Application" dir=in action=allow program="C:\MyApp\MyApp.exe" enable=yes
netsh firewall add allowedprogram program=C:\MyApp\MyApp.exe name="My Application" mode=ENABLE scope=CUSTOM addresses=157.60.0.1,172.16.0.0/16,LocalSubnet profile=Domain | netsh advfirewall firewall add rule name="My Application" dir=in action=allow program="C:\MyApp\MyApp.exe" enable=yes remoteip=157.60.0.1,172.16.0.0/16,LocalSubnet profile=domain
netsh firewall add allowedprogram program=C:\MyApp\MyApp.exe name="My Application" mode=ENABLE scope=CUSTOM addresses=157.60.0.1,172.16.0.0/16,LocalSubnet profile=ALL | Изпълнете следните команди:netsh advfirewall firewall add rule name="My Application" dir=in action=allow program="C:\MyApp\MyApp.exe" enable=yes remoteip=157.60.0.1,172.16.0.0/16,LocalSubnet profile=domainnetsh advfirewall firewall add rule name="My Application" dir=in action=allow program="C:\MyApp\MyApp.exe" enable=yes remoteip=157.60.0.1,172.16.0.0/16,LocalSubnet profile=private

<!--EndFragment-->
</body>
</html>


