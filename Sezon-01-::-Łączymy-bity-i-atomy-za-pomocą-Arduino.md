# Sezon 01 :: Łączymy bity i atomy za pomocą Arduino

## Poruszone zagadnienia
- Wprowadzenie: [BLENDING BITS AND ATOMS. FUTURE OF INTERACTION WITH DIGITAL WORLD](https://github.com/CreativeCodingPL/PhysicalComputing/blob/gh-pages/s01_PhysicalComputing.pdf) 
- Piny cyfrowe: https://www.arduino.cc/en/Tutorial/DigitalPins
- Piny cyfrowe jako sposób na sterowanie np. diodą LED. Tryb pracy OUTPUT. 
- Dioda świecąca LED. Więcej o diodzie tu: https://learn.adafruit.com/all-about-leds/overview
- PWM, czyli regulacja mocy poprzez pin cyfrowy. Takie udawanie świata analogowego na pinie cyfrowym poprzez zastosowanie pewnej sztuczni zwanej PWM. Więcej o tym tu: https://www.arduino.cc/en/Tutorial/PWM, albo na wypasie (trochę za szczegółowo ;)) opisane tu: http://forbot.pl/blog/artykuly/elektronika/kurs-elektroniki-ii-6-sterowanie-sygnalem-pwm-id9527
- Serwomechanizm, czyli silniczek z przekładnią i końcówką (na którą możemy zakładać "cosiki" zwane też orczykami), którą możemy ustawić pod kontem od 0 do 180 stopni. Więcej o serwomechanizmie tu: https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors/  
- Biblioteka Servo: https://www.arduino.cc/en/Reference/Servo

### Wprowadzone polecenia, zmienne, stałe, typy itp.
digitalWrite(), delay(), analogWrite(), map(), Servo, Servo.write(), Servo.attach(), OUTPUT, pinMode()

### Wprowadzone sensory i aktuatory
- Aktuatory: Led (dioda świecąca), Servo (serwomechanizm)

## Praca domowa
Serwo pokazuje która z dwóch diod ma się zapalić. Im bliżej cosik serwa wskazania diody tym dioda staje się jaśniejsza, czym dalej tym ciemniejsza i jak zaczyna się zbliżać do wskazania drugiej tym druga jaśniejsza itd. Ma być takie wrażenie u obserwatora: a teraz ty się zapal, a teraz ty itd.
 
## Materiały pomocnicze
- Learn Arduino - fajny kurs zrobiony przez adafruit: https://learn.adafruit.com/series/learn-arduino
- Arduino strona projektu: https://www.arduino.cc
- Arduino podstawowe przykłady: https://www.arduino.cc/en/Tutorial/BuiltInExamples
- Dioda LED: https://nettigo.pl/products/dioda-led-czerwona-10-mm-40-100-mcd-60-st
- Serwo: https://nettigo.pl/products/sg90-serwomechanizm-modelarski