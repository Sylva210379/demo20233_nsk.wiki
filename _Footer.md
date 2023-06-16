НАСТРОЙКА SSH
НА WEB-L 
вводим эту команду первой
![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/7055184e-0495-4f1f-bb56-90a3627ea007)

Раскоменчиваем
![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/16a5f63a-96c7-404c-9767-f4b341f4d4f9)

Рестартим ssh

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/6fdf9f91-5476-4aca-a5bc-62022399cd82)

Проверка ssh

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/bbc517fb-4694-432c-ae64-dc599f18881b)

Чтобы выйти из SSH нажми CTRL+D 
НАСТРОЙКА SSH
НА WEB-R И RTR-R (по видосу на RTR-L не делает)
ВСЕ ТОЖЕ САМОЕ 

----------------------------------------------------------------------

НАСТРОЙКА МАРШРУТИЗАЦИИ
НА RTR-L RTR-R и ISP

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/378c5df4-00df-40c4-a1f5-03d76616bdf3)

расском

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/2c4ba512-aa7b-47f5-922a-734beabcc3a2)

---------------------------------------------------------------------------------------------------------

РАЗДАЧА IP АДРЕЕСОВ
Установка nmtui

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/5d551e5c-cfa4-4473-af41-60d0f734334f)

ДЛЯ WEB-L Gateway это RTR-L
А DNS ЭТО SRV

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/70ec6cdb-c6cc-4d66-b196-df9ec4950e46)

ДЛЯ WEB-R Gateway это RTR-R
А DNS ЭТО RTR-L

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/40d762c7-9fc6-4fdb-81d1-3f4796df8d15)

ISP СМОТРИМ ПО МАКУ

ДЛЯ RTR-L (который смотрит на ISP) Gateway это ISP
А DNS ЭТО SRV

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/06f6625c-4175-45ba-bbae-ccac9ec7cfcb)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/88bcda14-8576-4816-9541-9954406608cb)

ТОЖЕ САМОЕ И У RTR-R (который смотрит на ISP)
DNS У НЕГО ЭТО RTR-L

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/fb89def7-eaf7-4ba2-98c3-b51783a3103c)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/bcacae29-eb5e-4efa-8bae-87224fc8c439)

----------------------------------------------------------------------------------------------

НАСТРОЙКА FIREWALLD
ДЛЯ RTR-L 

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/4c5fb99b-ee66-48eb-95b8-f20ceca32484)

проверка

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/2decc574-9461-41ef-9d47-8991d7621bf6)

удаляем из паблика

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/a822c469-6067-4175-ab51-508af5a2f540)

ТУТ ДЕБИЛ НАПИСАЛ НЕ ПРАВИЛЬНО EXTERNAL

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/8c88e6ca-d97a-45f2-ac32-9e4b30e8b407)

ПРОВЕРКА

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/39c6e70a-bc57-4bb1-80b7-f2acd2c7d62e)

Добавляем сервисы

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/5656df2a-fa77-45f3-80ee-77da87070079)

НА 22 И 80 ПОРТУ IP адресс WEB-L

НА 53 SRV

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/2a09e4a0-5d61-419e-a512-eb70e839ba05)

ДОБАВЛЯЕМ ПОРТ ДЛЯ VPN

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/fbc9f86b-7ae4-4c06-bf00-6e80bc9938f8)

!!!!!!!!!!!!!!!!!!!!!!!!!!!! КОМАНДА ДЛЯ СОХРАНЕНИЯ !!!!!!!!!!!!!!!!!!!!!!!

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/58f96b87-6ebf-4132-9141-f8ce583b8e50)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/c0126177-fa0a-405e-a5d5-561eedb48d21)

НАСТРОЙКА FIREWALLD

ДЛЯ RTR-R

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/f812c4e7-ed22-4ac7-8e25-6404e1cd5e4e)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/7c9142ab-cc08-4119-a048-0ea98a9d0ef3)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/1f667ef3-9123-4590-9077-37b51d77b2c7)

IP адрес от WEB-R

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/0db1104a-1b96-4d84-a3d2-9741ccbdb077)

ПРОВЕРКА

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/32748d9e-fcf2-44a0-9892-6344d3eca92a)

!!!!!!!!!!!!!!!!!!!!!!!!!!!! КОМАНДА ДЛЯ СОХРАНЕНИЯ !!!!!!!!!!!!!!!!!!!!!!!

И РЕЛОАД

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/d023708c-221a-41b1-a7cc-1d65f78c786b)

ВСЕ ГОТОВО ПРОВЕРЯЕМ

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/f2d42877-323e-4f7b-b34a-4fb0ab882cf4)

-------------------------------------------------------------------------

WIREGUARD

НА RTR-L

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/1b212488-cd35-4ef4-981b-a398fc8b3053)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/f94e87b2-8dc5-4266-b344-0c1c3b28b705)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/55870da0-3769-4f54-9c05-592bb6f20f5d)

IP ПРАВОЙ ПОДСЕТКИ
ДАУН ОПЯТЬ НЕПРАВИЛЬНО НАПИСАЛ INTERFACE

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/355630f5-0b78-4b0a-9d7c-af7fed2f2df9)

проверка ключа

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/72c8025e-d6b6-4225-aab6-c5c10a29d5dd)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/5363394f-efc9-4b9b-aa7c-49a0e156469f)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/37bd8b5e-bdec-4586-abfe-7c9293157d43)

!!!!!!!!!!!!!!!!!! КОМАНДЫ НА RTR-R !!!!!!!!!!!!!!!!!!!!!!!!!!!

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/d964bff3-3854-4384-9deb-e9ea282e6a86)


ОПЯТЬ КОМАНДЫ ДЛЯ RTR-L

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/1c7c17b4-ca4e-4dec-88bb-f0bbcc6af312)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/45021b1d-bd05-48b9-8ce0-7ad52adbe297)

ПЕРЕДАЧКА КЛЮЧЕЙ УКАЗЫВАТЬ IP RTR-R

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/47ce0ebf-8609-45f0-a625-3de607399aa9)

КОМАНДЫ ДЛЯ RTR-R

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/d0de03e6-541a-4f2e-b82f-75c373d70e04)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/37d80831-8f90-4e16-8716-fd8f9424fc43)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/7db590fa-adda-4655-97b1-641a12149aa1)

ПРОВЕРОЧКА

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/290a1d7a-43b8-4819-8124-7c82be668ec2)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/c07b4edd-9e65-4192-bcd2-acafe30cc4db)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/8c1e2900-3b36-4e8d-bb08-4bdcd13b8db4)

![image](https://github.com/Sylva210379/demo20233_nsk/assets/136780052/f60b79be-e5da-461c-bd25-a604cd520e6f)





