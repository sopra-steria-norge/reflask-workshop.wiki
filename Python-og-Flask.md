## Opprettelse av virtual environment:
"Virtual environment" er et miljø hvor koden kan kjøres uforstyrret. Det er fordel å ha et virtual environment slik at ikke andre pakker eller utvidelser som finnes globalt på maskinen, kommer i konflikt med koden som skal kjøres i dette prosjektet. Det fine med et virtual environment er at man enkelt kan "nuke" dette dersom man skulle få problemer. Det er også en måte å sikte at alle som jobber på et prosjekt, skal kunne kjøre den samme koden med de samme spesifikasjonene tilgjengelig inne i det virtuelle miljøet. Det kan sees på som en boks som kjører koden, alt som skal brukes i det virtuelle miljøet må eksistere inne i denne boksen.

Det virtuelle miljøet kan opprettes på følgende måte:
- Åpne en terminal hvor python er tilgjengelig (sjekk at det er riktig versjon dersom du har flere tilgjengelig)
- Naviger inn i mappen hvor filene til repoet ligger og gå til backend-mappen: `.../reflask/backend`
- Opprett det virtuelle miljøet ved å skrive `python -m venv venv`
    - alternativt dersom det eksistere flere versjoner av python på maskinen kan miljøet opprettes ved å benytte `path/to/python.exe -m venv venv` (eksempel i windows)

## Aktivering av Virtual environment
### Windows-terminal
`.\venv\Scripts\activate` - for å aktivere det virtuelle miljøet.  
`.\venv\Scripts\deactivate` - for å gå ut av det virtuelle miljøet.  

### Linux/Mac-terminal
`source /venv/bin/activate` - for å aktivere det virtuelle miljøet.  
`deactivate` - gå ut av det virtuelle miljøet.  

Etter aktivering vil det set ut noe ala dette i terminalen hvor `(env)` signaliserer at man er i et aktivt virtuelt miljø:
```
$ source venv/Scripts/activate
(env)
```


# Hva er FLASK:
TL;DR: Web-rammeverk skrevet i Python.

Flask er et micro web-rammeverk skrevet i Python. Det er klassifisert som et mikrorammeverk fordi det ikke krever spesielle verktøy eller biblioteker. Det har ikke noe abstraksjonslag for databaser, skjemavalidering eller andre komponenter der eksisterende tredjepartsbiblioteker tilbyr vanlige funksjoner. Flask støtter imidlertid utvidelser som kan legge til applikasjonsfunksjoner som om de ble implementert i selve Flask. Eksempler på slike utvidelser er skjemavalidering, filopplastingshåndtering og ulike moduler for autorisasjon og autentisering.

### Starte et enkelt Flask-prosjekt
- Aktiver det virtuelle miljøet som vi opprettet tidligere
- Installere flask med følgende kommando: `pip install flask`
- opprett en app.py-fil (dette har vi allerede gjort i repoet)

```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return "Hello from FLASK"
```

Dette er alt som skal til for å sette opp et nytt prosjekt i Flask. Vi kan nå kjøre serveren med å skrive `flask run` i terminalen. Serveren vil nå starte opp på `http://127.0.0.1:5000/`

Bra jobba, du har nå laget en enkel Flask applikasjon! 

Men dersom man endrer på det metoden returnerer er vi nødt til å starte serveren som vi startet med `flask run` på nytt hver gang.
For å løse dette kan vi legge til en "main"-funksjon nederst i app.py-filen vår:

```
if __name__ == '__main__':
    app.run(debug = True)
```

Istedenfor å skrive `flask run` kan vi heller kjøre dette som en python-fil ved å bruke kommandoen `python app.py`. 
Serveren vil nå kjøre helt til den blir avsluttet, og eventuelle endringer som kommer inn vil automatisk restarte serveren. Dette skal vi se et eksempel på nå.

### Legge til et nytt endepunkt
Vi ønsker nå å legge til et endepunkt for å vise et timestamp til brukeren:

```
from datetime import datetime

...

@app.route('/timestamp')
def get_timestamp():
    dateTimeObj = datetime.now()
    timestampStr = dateTimeObj.strftime('%d-%b-%Y (%H:%M:%S)')
    return 'Current Timestamp : ' + timestampStr

```


## Installering av nødvendige pakker for senere bruk
pip install -r requirements.txt


Motivasjon:
Se hvor enkelt man kan koble React og Flask sammen og se hvilke fordeler backend i python gir.