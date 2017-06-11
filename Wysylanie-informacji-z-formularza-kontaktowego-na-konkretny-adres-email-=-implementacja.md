## Mechanizm wysyłania maili składa się z 2 części :
* właściwego serwisu, który ma stronę kontaktową, poprzez którą można wysłać wiadomość do
administratora systemu/serwisu;
* serwera „proxy”, który pośredniczy w wysyłaniu tej wiadomości

### Na początek część 2 „układanki” :
procedura instalacji serwera proxy do przesyłania wiadomości z adresu localhost na email administratora
serwisu (pod warunkiem, że wykorzystuje się do wysyłki konto na gmail) :
uruchomić terminal (lub cmd pod Windows) wydać polecenia :
* ng new backend
* cd backend
* npm install nodemailer --save
* npm install express --save
* npm install body-parser --save
* w katalogu src stworzyć plik sevrer.js
* node server.js

Od tego momentu serwer proxy jest w trakcie nasłuchiwania (LISTENING on port 3000).

**nodemailer** współpracuje również z innymi serwerami pocztowymi, wykorzystano serwer gmail jako serwer testowy. 

### Poniżej opis części 1 „układanki” :
wystarczy na adres http://localhost:3000/send-mail wysłać zapytanie typu **POST**, aby wiadomość została
dostarczona na adres administratora serwisu (w podanym przykładzie : admin@poczta.pl ) - przykładowo
robi to aplikacja napisana w Angular2.

Aplikacja może (wręcz powinna) być tworzona w innym katalogu niż backend .

_Mechanizm wykorzystuje tylko node.js (07.06.2017)_

