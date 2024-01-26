Nazwa: BME280<BR>
 wilgotność: 10 %RH do 100 %RH, <BR>
czujnik BME ma takie same parametry jak czujnik BME280 z tym, że BME dodatkowo mierzy wilgotność.<BR>

Nazwa: BMP280<BR>
Napięcie zasilania: 3,3V lub 5v - w zależności od czujnika
Pobór prądu: < 2mA

Zakres pomiaru ciśnienia: 300 - 1100hPa<BR>
Dokładność pomiaru (w zakresie 950...1050 hPa): 1hPa<BR>
Sygnały wyprowadzone na złącze 1x6 (raster 2,54mm)<BR>
Dwa otwory mocujące o średnicy 3mm<BR>
Zakres temperatur pracy: -40 - +85°C<BR>
Wymiary modułu: 16mm x 12mm x 3mm<BR>
Magistrala I2C, lub SPI<BR>

Piny: GND; V **3 lub 5 V** - należy zwrócić uwagę jakie zakupimy; SCL; SDA<BR>

Po podpięciu i konfiguracji urządzeń w SUPLI należy wybrać adresy najlepiej oba x76 i x77 wtedy nam powinno się coś zgłosić - że działa. Jeśli się nic nie zgłosi to coś mamy, źle podpięte.  Jeśli już wiemy, który adres czy 76 czy 77 to konfigurujemy jeszcze raz w SUPLI urządzenie - usuwając je wcześniej ze swojej SUPLI - (będzie konflikt adresów)<BR>
**Oba czujniki możemy rozróżnić tym, iż BME ma na płytce obudowę metalową z podstawą kwadratu BMP zaś prostokąta**<HR>
BMP280 poniżej
![BMP280](https://www.ebmia.pl/275411-large_default/bmp280-czujnik-cisnienia-i-temperatury-arduino.jpg)<BR><HR>
BME280 poniżej<BR>
![BME280](https://cdn2.botland.com.pl/44358-pdt_540/bme280-czujnik-wilgotnosci-temperatury-oraz-cisnienia-110kpa-i2cspi-33v.jpg)
<BR>
![TYł](https://cdn1.botland.com.pl/44359/bme280-czujnik-wilgotnosci-temperatury-oraz-cisnienia-110kpa-i2cspi-33v.jpg)
