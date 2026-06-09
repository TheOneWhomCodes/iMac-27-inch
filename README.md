# Commands!


## Fan Commands

Als u hem voor het eerst instelt moet u dit installeren.

```
sudo apt install mbpfan
```

Hierna kunt u hem enablen met

```
sudo systemctl enable mbpfan
```

En hom echt te starten moet u dit schrijven:

```
sudo systemctl start mbpfan
```

Natuurlijk moet u hem eerst **nog configureren**, en om dat te doen moet u in de de mbpfan.conf zien te geraken!

En natuurlijk heeft u dan een **text editor** nodig om aanpassingen er in te maken.

*Voor dit voorbeeld gebruik ik nano*

```
sudo nano /etc/mbpfan.conf
```

**OPGELET**: U moet sudo gebruiken, anders heeft u geen schrijf rechten!!

Daarna kunt u de snelheden aanpassen met hoe snel ze moeten draaien minimaal en maximaal.

*U kunt ze zo toevoegen onderaan het bestand*

```
min_fan1_speed = 1500
max_fan1_speed = 6000
```

**OPGELET**: Wanneer u een aanpassing maakt, moet u het systeem restarten, om die aanpassingen te zien.

En dat kunt u zo doen:

```
sudo systemctl restart mbpfan
```



