### using 3g modem on linux

firs install vwdial
```
sudo apt install wvdial
sudo nano /etc/wvdial.conf
```
add these into file:
```
[Dialer 3gconnect]
Modem = /dev/ttyUSB0
Init1 = ATZ
Init2 = ATQ0 V1 E1 S0=0 &C1 &D2 +FCLASS=0
Init3 = AT+CGDCONT=1,"IP","MTNIrancell"
Stupid Mode = 1
Modem Type = Analog Modem
Phone = *99***1#
ISDN = 0
Username = { }
Password = { }
Baud = 9600
```
issue this command
```
wvdial 3gconnect
```