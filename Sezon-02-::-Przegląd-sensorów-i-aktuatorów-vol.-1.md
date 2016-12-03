# Sezon 02 :: Przegląd sensorów i aktuatorów vol. 1

## Poruszone zagadnienia
- PWM, czyli regulacja mocy poprzez pin cyfrowy. Takie udawanie świata analogowego na pinie cyfrowym poprzez zastosowanie pewnej sztuczni zwanej PWM. Więcej o tym tu: https://www.arduino.cc/en/Tutorial/PWM, albo na wypasie (trochę za szczegółowo ;)) opisane tu: http://forbot.pl/blog/artykuly/elektronika/kurs-elektroniki-ii-6-sterowanie-sygnalem-pwm-id9527
- Pomiar odległości za pomocą fal ultradźwiękowych (czyli ponad 40kHz człowiek nie usłyszy). Więcej o tym znajdziecie tu: https://botland.com.pl/content/144-pomiar-odleglosci-z-wykorzystaniem-arduino-i-czujnika-hc-sr04-lub-us-015
- Adresowalne diody świecące RGB zwane Nopixel (ładnie). My mamy model WS2812B. Więcej o tym znajdziecie tu: https://learn.adafruit.com/adafruit-neopixel-uberguide/overview

### Wprowadzone polecenia
analogWrite(), 

### Wprowadzone sensory i aktuatory
- Sensory: Czujnik odległości, Przycisk, Potencjometr obrotowy
- Aktuatory: Servo, Buzzer, NeoPixele

## Praca domowa
Instalacja Samograj. 
Zasada dziania: Serwomechanizm porusza kawałkiem tektury tak, że tektura pojawia się w polu widzenia ultradźwiękowego czujnika odległości. Jeżeli czujnik wykryje, że pojawiła się tektura, to instalacja odsuwa tekturę tak, by była poza polem widzenia serwomechanizmu. Jeżeli instalacja wykrywa, że nić nie ma w polu widzenia czujnika odległości (tu żeby nie było zakłóceń dobrze postawić coś na stałe w pewnej odległości od sensora np. 50 cm dalej) wtedy przesuwa kawałek tektury tak, żeby weszła w pole widzenia sensora odległości itd. Jednocześnie wartości odległości odczytywane przez sensor odległości zamieniane są na dźwięki za pomocą brzęczyka (buzzera). Miłego słuchania :). Żeby wszyscy mogli posłuchać nagrajcie na wideo działanie instalacji wrzućcie na slacka pod #domowe. 
 
## Materiały pomocnicze
- Czujnik odległości: https://botland.com.pl/ultradzwiekowe-czujniki-odleglosci/1420-ultradzwiekowy-czujnik-odleglosci-hc-sr04-2-200cm.html
- Przycisk: https://botland.com.pl/tact-switch/377-tact-switch-6x6-43mm-tht-5szt.html
- Buzzer: https://nettigo.pl/products/buzzer-bez-generatora-5v
- Neopixel: https://botland.com.pl/paski-led-adresowane/5446-pasek-led-rgb-ws2812b-cyfrowy-adresowany-ip65-60-ledm-18wm-5v-5m.html
- Burn resistor: https://youtu.be/__vgubXUfFg