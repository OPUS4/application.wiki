Momentan befindet sich die Entwicklung von OPUS 4 im Umbruch. Um die Kompatibilität mit aktuellen und zukünftigen Betriebssystemen sicherzustellen, müssen alte Abhängigkeiten, alte Softwarebibliotheken, durch aktuelle Versionen ersetzt werden.

OPUS 4 verwendet bisher immer noch Zend Framework 1, dass nur mit PHP bis zur Version 7.1 verwendet werden kann. Der Code muss auf Laminas, dem Nachfolder des Zend Framework, umgestellt werden. Dafür sind umfangreiche Arbeiten am Code von OPUS 4 notwendig, vieles wird aber auch gleich bleiben. Ein Umstieg auf eine völlig neue Plattform wäre noch aufwendiger.

Durch den Umstieg auf Laminas muss auch die Anbindung an die Datenbank neu implementiert werden. Die alte Implementation basiert auf Zend Framework 1 und funktioniert nicht mehr mit der DB-Funktionalität in Laminas. Außerdem wird Laminas-DB nicht mehr weiter entwickelt. Die Empfehlung ist auf andere Technologien, wie Doctrine umzusteigen. 

# Kommende Releases

## OPUS 4.7.2

In dieser Version soll die Application und alle anderen OPUS 4 Pakete von der Implementation im Framework gelöst werden. OPUS 4 soll unabhängig von der konkreten Umsetzung der Datenbankanbindung werden, um diese dann mit Doctrine neu implementieren zu können, ohne dabei den restlichen Code noch einmal anpassen zu müssen. Das soll denn Umbau erleichtern. Dafür muss auch Funktionalität die bisher im Framework mit der Datenbankanbindung vermischt ist, z.B. für DOIs mit DataCite und die XML Generierung, aus dem Framework herausgezogen werden.

## OPUS 4.8

TODO 

## OPUS 4 v5.0

TODO 

## OPUS 4 v5.1

TODO 

# Dokumentation

TODO 

# OPUS 4 Community

TODO

## Externe Entwicklung

TODO

