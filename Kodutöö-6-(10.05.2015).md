5.1. Jõudlustestid:

Jõudlustestide analüüs asub:
https://github.com/Nasty94/LK-Consulting/tree/master/project%20description/Load%20and%20performance%20testing

5.2. Automaattestid:

Testide skript asub:
https://github.com/Nasty94/LK-Consulting/blob/master/Automaattestid_selenium.py

Skript on kirjutatud Pythonis ja käivitub kui arvutis jookseb selenium server.
Antud hetkel genereerib skript HTML raporti ja vajab selleks HTMLTestrunnerit.

1) Commentsüsteemi test - OK

2) Registreerimistest - OK

3) Login test - Test ei tee google sign-ini, sest ei tahtnud oma google'i parooli netti jagada

4) Tellimuse tegemise test - OK

Kõik toimingud tekitavad lehel mingisuguse muutuse või laevad lehele uut teksti. Testid kontrollivad soovitud tulemuse saamist kontrollides, kas lehel on vastav tekst.