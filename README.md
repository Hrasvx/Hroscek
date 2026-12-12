# Hrošček: Maturitetna naloga

----

IDEJA: Robot s štirimi nogami, kateri je kontroliran preko WiFi dostopne točke.

## Opis
Robot zna hodit, se sprehajat naprej in nazaj, se obrača, ...

Ta projekt sem izbral ker imam že nekaj izkušenj z mikrokontroleri in me zanimajo takšni projekti, 
//se moren dodate

## Komponente
| Modul | Količina | Opomba |
|---|---|---|
| ESP32 S3 mini | 1 | mikrokrmilnik |
| Servo motor 180° | 8 | 2x na nogo |
| baterija 3,7 V | 1 | 2000mAh |
| Step-up / regulator | 1 | 5V |
| Ohišje / 3D tisk | 11 | / |

VEZAVE:
|GPIO|povezan na|
|---|---|
| 1 | bon še napiso |
| 2 | bon še napiso |
| 4 | bon še napiso |
| 6 | bon še napiso |
| 8 | bon še napiso |
| 10 | bon še napiso |
| 13 | bon še napiso |
| 14 | bon še napiso |

## Napajanje
Robot pridobiva napajanje iz 3V 2000mAh Li-Po baterije, ki je povezana na 5V regulator.

## Težave
/ / /

## TODO
- [x] Priprava plošče
- [ ] Baterija
- [ ] Testiranje Hoje
- [x] Preizkus servo motorjev
- [ ] Spletni vmesnik
- [ ] Pritrjevanje ohišja

## Slike
<img src="Slike/plosca.webp" alt="Prva vezava" width="300"> <img src=Slike/plosca_ohisje.webp alt="plosca na ohisju" width="300">
