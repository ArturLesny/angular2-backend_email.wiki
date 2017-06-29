Standardowo, do wysyłania informacji na wskazany adres email odpowiedzialny jest backend (najczęściej skrypty php). 
Ponieważ nie korzystamy z backend-u, rozwiązania te nie są analizowane.

Znaleziono 3 inne rozwiązania :

* **Rozwiązanie 1**

Możliwość wykorzystania pakietu node : **nodemailer**, czyli w ramach pakietu node uruchomienie serwera, który ma zapisane dane do współpracy z danym serwerem pocztowym, poprzez który można wysłać wiadomości email.
Więcej informacji na stronie : https://nodemailer.com/
Jest to hybryda, bo w ramach node.js uruchamia się dodatkowy serwer, który pełni funkcję backend-u.

* **Rozwiązanie 2**

Możliwość skorzystania z API serwera : https://www.mailgun.com/
Przy 10.000 emaili/miesiąc usługa jest bezpłatna (głównie do celów testowych).
Wysyłanie zapytań do serwera, kończy się ich odrzucaniem :
Zablokowano żądanie do zasobu innego pochodzenia: zasady „Same Origin Policy” nie pozwalają wczytywać zdalnych zasobów z „https://................”. (brakujący token „authorization” w nagłówku CORS „Access-Control-Allow-Headers” w żądaniu CORS OPTIONS)
Znalazłem informację, że : nie chce obsługiwać adresu **localhost:4200**, bo weryfikuje domenę "serwera WWW", ale na stronie serwera jest podane, że powinien obsługiwać do 5 "autoryzowanych" adresów e-mail. 
( https://disqus.com/home/discussion/nraboy/send_emails_in_an_ionic_2_app_via_the_rackspace_mailgun_api/ )

* **Rozwiązanie 3**

Możliwość skorzystania z serwera : https://formspree.io/
Przy 1.000 emaili/miesiąc usługa jest bezpłatna (głównie do celów testowych).
Teoretycznie wystarczy wykorzystać bardzo prosty kod html, który na stronie serwera działa, choć wywołuje "capcha", 
zaś próba wykorzystania go na własnej stronie nie działa - nie wysyła zapytań do serwera.
Próba zamiany na kod w angular2 kończy się wysyłaniem zapytań do serwera, jednak są one odrzucane :
Zablokowano żądanie do zasobu innego pochodzenia: zasady „Same Origin Policy” nie pozwalają wczytywać zdalnych zasobów z „https://................”. (brakujący token „authorization” w nagłówku CORS „Access-Control-Allow-Headers” w żądaniu CORS OPTIONS)

_Nie udało się żadnego z powyższych rozwiązań uruchomić na serwerze **localhost**. (26.05.2017)_

_Rozwiązanie 3 bez problemu działa na serwerze o adresie/domenie publicznej._