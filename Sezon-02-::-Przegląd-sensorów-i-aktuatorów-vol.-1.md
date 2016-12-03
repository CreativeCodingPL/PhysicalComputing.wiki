# Sezon 02 :: Przegląd sensorów i aktuatorów vol. 1

## Poruszone zagadnienia
- Piny cyfrowe jako wejścia sygnałów, czyli pn. odczytywanie stanu przycisku. Tryb pracy INPUT.
- Tryb pracy pinu INPUT_PULLUP, czyli o włączaniu wewnętrznego rezystora za pomocą kodu. WoW! Można tworzyć obwody elektroniczne kodem?!
- Serial, czyli przesyłanie danych pomiędzy Arduino i komputerem. Podgląd transmisji z pomocą serial monitor.
- Wejścia analogowe, czyli o przetwarzaniu wartości ciągłych ze świata rzeczywistego na postać cyfrową np. temperatura, waga, jasność światłą itp. Więcej o tym tu: https://www.arduino.cc/en/Tutorial/AnalogInput
- Potencjometr obrotowy, czyli zamiana konta obrotu na opór, który możemy zamienić na napięcie i odczytać wejściem analogowym :D więcej o tym tu: https://www.arduino.cc/en/tutorial/potentiometer
- PWM, czyli regulacja mocy poprzez pin cyfrowy. Takie udawanie świata analogowego na pinie cyfrowym poprzez zastosowanie pewnej sztuczni zwanej PWM. Więcej o tym tu: https://www.arduino.cc/en/Tutorial/PWM, albo na wypasie (trochę za szczegółowo ;)) opisane tu: http://forbot.pl/blog/artykuly/elektronika/kurs-elektroniki-ii-6-sterowanie-sygnalem-pwm-id9527
- Pomiar odległości za pomocą fal ultradźwiękowych (czyli ponad 40kHz człowiek nie usłyszy). Więcej o tym znajdziecie tu: https://botland.com.pl/content/144-pomiar-odleglosci-z-wykorzystaniem-arduino-i-czujnika-hc-sr04-lub-us-015
- Generowanie prostych dźwięków generatora częstotliwości polecenie tone() i buzzera. Więcej o tym tu: https://www.arduino.cc/en/Reference/Tone
- Adresowalne diody świecące RGB zwane Nopixel (ładnie). My mamy model WS2812B. Więcej o tym znajdziecie tu: https://learn.adafruit.com/adafruit-neopixel-uberguide/overview

### Wprowadzone polecenia, zmienne, stałe, typy itp.
analogWrite(), analogRead(), Serial.begin(), Serial.println(), INPUT_PULLUP, constrain(), tone()

### Wprowadzone sensory i aktuatory
- Sensory: Czujnik odległości, Przycisk, Potencjometr obrotowy
- Aktuatory: Servo, Buzzer, NeoPixele

## Praca domowa
Instalacja Samograj. 
Zasada dziania: Serwomechanizm porusza kawałkiem tektury tak, że tektura pojawia się w polu widzenia ultradźwiękowego czujnika odległości. Jeżeli czujnik wykryje, że pojawiła się tektura, to instalacja odsuwa tekturę tak, by była poza polem widzenia serwomechanizmu. Jeżeli instalacja wykrywa, że nić nie ma w polu widzenia czujnika odległości (tu żeby nie było zakłóceń dobrze postawić coś na stałe w pewnej odległości od sensora np. 50 cm dalej) wtedy przesuwa kawałek tektury tak, żeby weszła w pole widzenia sensora odległości itd. Jednocześnie wartości odległości odczytywane przez sensor odległości zamieniane są na dźwięki za pomocą brzęczyka (buzzera). Miłego słuchania :). Żeby wszyscy mogli posłuchać nagrajcie na wideo działanie instalacji wrzućcie na slacka pod #domowe. 
 
## Materiały pomocnicze
- Czujnik odległości: https://botland.com.pl/ultradzwiekowe-czujniki-odleglosci/1420-ultradzwiekowy-czujnik-odleglosci-hc-sr04-2-200cm.html
- Potencjometr: https://botland.com.pl/potencjometry/2168-potencjometr-obrotowy-10-kom-liniowy-18-w.html?search_query=potencjometr&results=259
- Przycisk: https://botland.com.pl/tact-switch/377-tact-switch-6x6-43mm-tht-5szt.html
- Buzzer: https://nettigo.pl/products/buzzer-bez-generatora-5v
- Neopixel: https://botland.com.pl/paski-led-adresowane/5446-pasek-led-rgb-ws2812b-cyfrowy-adresowany-ip65-60-ledm-18wm-5v-5m.html
- Burn resistor: https://youtu.be/__vgubXUfFg