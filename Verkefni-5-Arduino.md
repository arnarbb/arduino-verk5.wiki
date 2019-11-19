 ## 5.1 Pushbutton (Digital Input)
### Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)? 

Þá gerist ekki neit því gnd þarf að vera til að rafeindirnar fari eh

### Afhverju þarf pinni 2 að vera tengdur við jörð?

 Til þess að fá rafmagnið út á brautina

### Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt. 
           buttonState = digitalRead(7);
           
             if (buttonState == HIGH) {
               digitalWrite(13, LOW);
             } else {
               digitalWrite(13, HIGH);
             }
# 5.2 Potentiometer (Analog Input)

### Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
Það er hægt að snúa og með þvi breita tölunum sem hann gefur út. hann er teingdur i 5v og gefur út tölur frá 0 upp í 1023
### Hvað gerist ef við tengjum digital skynjara við analog pinna?
Hann sínir okkur þa tölurnar volltin breitast fra 0 upp i 5
# 5.3 Using the Serial Monitor
### Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
Þetta stýrir hversu oft mælirin tekur in nýar tölur á milli secóntu
# 5.4 Photorestistor (Analog Input)
### Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
senserValue(A0) getur verið frá 0-1023 en við viljum breita þanig að það er 0-255 svo það henti LED peruni betur. 

