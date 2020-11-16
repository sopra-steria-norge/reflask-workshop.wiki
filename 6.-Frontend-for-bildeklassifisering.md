Vi skal nå sette opp det vi trenger for å:

- Vise en videostrøm fra enhetens kamera i browseren.
- Ta ut et bilde fra denne videostrømmen.
- Sende dette bildet til backend for å klassifisere det med maskinlæringsmodellen vår.

Alt som er beskrevet over skal foregå i komponentet Classifier, som ligger i ```/features/classifier/index.tsx```.

**NB:** Dersom du ikke er kjent med React fra kan dette steget muligens virke litt overveldende sammenlignet introduksjonsdelen. Vi skal derfor raskt gå gjennom litt teori for å forsøke å forklare deler av funksjonaliteten i React som vi skal bruke i dette komponentet. 

Hvis du allerede er kjent med React hooks kan du hoppe over de neste avsnittene.

## Hva er Hooks i React?

Komponentet vi nå skal lage er et *funksjonskomponent*. Funksjonskomponenter fungerer på en litt annen måte en *klassekomponenter* i React, og har ikke de samme metodene for å eks. sette tilstand eller reagere på komponentets livssyklus. For å dra nytte av denne typen React-funksjonalitet i funksjonskomponenter finnes det innebygde metoder - såkalte *hooks* - som lar oss eks. kontrollere tilstand (state) i komponentet.

**I dette komponentet skal vi bruke 3 forskjellige React hooks:**

 - `useState()` - Gjør det mulig å gi komponentet en tilstand. Når vi kaller på `useState()` hooken i komponentet får vi en array med to verdier tilbake. Første verdi holder på selve tilstanden, og den andre verdien er en funksjon vi kan kalle på for å oppdatere tilstanden. Hver gang vi kaller på denne funksjonen vil komponentet rendre på nytt, og den nye verdien vil bli oppdatert med det vi sendte inn i funksjonen.

**Eksempel:**
 ```jsx
 const [count, setCount] = React.useState(0);

 return (
   <p>Teller er nå: {count}</p>
   <button onClick={() => setCount(count + 1)}>Inkrementer teller</button>
   <button onClick={() => setCount(count - 1)}>Dekrementer teller</button>
 )
 ```


**Eksempel:**
 - `useEffect()` - Lar oss utføre side effects som eks. å hente data fra et API. Denne tar i mot en callback-funksjon som den kjører hver gang React kaller på den, samt en liste med avhengigheter som vil trigger kjøring av `useEffect()` hver gang de endrer seg. Dersom vi angir en tom liste med avhengigheter, vil den kjøre én gang når komponentet rendres.

 ```jsx
  const PageComponent = (props) => {
  
  useEffect(() => {
    document.title = props.pageName;
  }, [props.pageName])
 
    return (
        ...
    );
  }
 ```

 I eksempelet over mottar vi verdien `pageName` i komponentet via props. Hver gang denne endres, vil `useEffect` kjøres og sette tittelen på siden til dette navnet vi mottok via props.

 - `useRef()` - Lar oss opprette et `ref` objekt i komponentet vårt. Dette objektet har en `.current` property som er mutable, og som kan holde på en hvilken som helst verdi. Denne vil persistere på tvers av rendringer, og kan være spesielt nyttig for å holde på referanser til DOM-noder som vi behøver direkte tilgang til, eksempelvis dersom vi behøver å sette fokus på et input element.

 **Eksempel:**
```jsx
const inputElement = useRef(null);

  const onButtonClick = () => {
    inputElement.current.focus();
  };

  return (
    <>
      <input ref={inputElement} type="text" />
      <button onClick={onButtonClick}>Sett fokus</button>
    </>
  );
```

For en mer detaljert forklaring på hooks, se den offisielle [React dokumentasjonen](https://reactjs.org/docs/hooks-reference.html) om hooks. 

## Classifier-komponentet

Det første vi skal gjøre er å rendre Classifier-komponentet som allerede ligger i prosjektet under `/features/classifier/index.js`. 

Åpne `App.jsx`, importer komponentet fra `features`-katalogen, og returner `<Classifier />` i stedet for HTML-snutten vi la inn tidligere.

```jsx
/* /frontend/src/app.jsx */
import React from "react";
import Classifier from "./features/classifier";
import "./styles.css";

  const App = () => {
    return (
      <Classifier />
    )
};

export default App;
```

Sørg for at `webpack-dev-server` kjører, og åpne applikasjonen i browseren. Du skal nå se det påbegynte Classsifier-komponentet rendret på skjermen.

## Video-elementet

For å kunne vise kameraets videostrøm skal vi benytte oss av et ```<video>```-element.

Vi har foreløpig ingen videostrøm å vise her, men vi begynner med å legge til et ```<video>``` element i komponentets return statement.

```jsx
// frontend/features/classifier/index.jsx 

<main>
  <div className="video-container">
    <video id="video" />
  </div>
</main>

```

For å senere kunne knytte video-elementet til en videostrøm fra kameraet senere må vi ha en referanse til det. 

Her benytter vi oss av React sin `useRef()` hook. 

Vi kaller på `useRef()` øverst i komponentet, og lagrer returverdien i en variabel vi kaller `videoRef`.

```js
// frontend/features/classifier/index.jsx 

const videoRef = useRef();
```

Deretter knytter vi `videoRef` til `<video>` elementet ved å bruke elementets `ref` property. Denne er en del av React, og gir oss en referanse til video-elementets DOM-node.

```jsx
// frontend/classifier/index.jsx 

<div className="video-container">
  <video ref={videoRef} id="video" />
</div>
```

Når vi sender videoRef-objektet til video-elementet slik, vil React automatisk sette ```videoRef.current``` til ```<video>```-elementets DOM-node. Gjennom denne referansen får vi via `videoRef` tilgang til HTMLMediaElement API-et tilknyttet video-elementet, som videre gir oss muligheten til å programmatisk kontrollere videoavspillingen med metoder som `play()` og `pause()`, eller definere video-kilden med attributten `srcObject`. Sistnevnte kan ta i mot et `MediaStream` objekt, som vi nå skal hente fra kameraet.

## Oppsett av kamera

For å kunne lese video fra kameraet på enheten vår skal vi ta i bruk web API-et [MediaDevices](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/mediaDevices).

> "The MediaDevices interface provides access to connected media input devices like cameras and microphones, as well as screen sharing. In essence, it lets you obtain access to any hardware source of media data." - MDN web docs.

Gjennom metoden ```navigator.mediadevices.getUserMedia()``` kan vi be om tilgang til kameraet på brukerens enhet. Metoden `getUserMedia()` tar i mot et konfigurasjonsobjekt, og returnerer et Promise som resolver til et MediaStream objekt dersom brukeren tillater tilgang til kameraet.

La oss definere en funksjon for å få tak i kameraets videostrøm.

```js
// frontend/classifier/index.jsx 

useEffect(() => {
  async function getCameraStream() {
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: false, video: { facingMode: 'environment' }
  })

    if(videoRef.current) {
      videoRef.current.srcObject = stream;
    }
  };
  getCameraStream();
}, [])
```

Vi ønsker at denne funksjonen skal kalles med en gang brukeren åpner siden, slik at vi umiddelbart ber om tilgang til kameraet. Den skal heller ikke brukes noen andre steder i komponentet. Vi kan derfor plassere den i `useEffect()`-metoden som allerede er definert i komponentet. Ettersom vi skal bruke `await` nøkkelordet til å vente på verdien fra `getUserMedia` må vi definere den som en async funksjon. Vi kaller på den med en gang, slik at den kjører med en gang React trigger `useEffect()` i komponentet.

Vi trenger ikke lyd fra kameraet i vår applikasjon, så vi setter `audio: false` i konfigurasjonsobjektet som vi sender inn i `getUserMedia()`. Vi setter også `facingMode: 'environment'` slik at vi automatisk bruker kameraet på baksiden dersom appen eks. kjøres på en telefon. Hvis brukeren gir tilgang til kameraet, vil `stream` inneholde et MediaStream objekt når `getUserMedia()` sitt Promise resolver.

For å nå knytte denne kamerastrømmen til video-komponentet kan vi bruke `videoRef` som vi definerte tidligere. Ettersom `videoRef` vil holde på en referanse til selve `<video>` elementet, vil den også ha elementets properties tilgjengelig gjennom ```.current``` attributten. Vi setter derfor ```videoRef.current.srcObject``` til ```stream``` objektet for å knytte disse sammen. For sikkerhets skyld sjekker vi også at ```videoRef``` objektet er initialisert før vi gjør det.

Nå vil `useEffect()` kalles ved komponentets første render. Da vil `getCameraStream()` funksjonen kalles, og forsøke å få tilgang til enhetens kamera. Dersom brukeren tillater dette, vil referansen til MediaStream objektet lagres i `srcObject` på `videoRef.current`, som igjen er knyttet til `<video>`-elementet.

Nå gjenstår det bare å starte videostrømmen.

## Visning av videostrømmen

I praksis trenger vi nå bare å kalle på ```.play()``` funksjonen på `videoRef.current` objektet. Denne vil forsøke å starte avspilling dersom ```<video>``` elementet har en gyldig videokilde tilknyttet. For å gjøre dette litt mer elegant, skal vi vente til video elementet er klart til å vise video. ```<video>``` elementet har en ```onCanPlay``` event som vi kan bruke til å starte videoen når browseren er klar.

Vi definerer en liten hjelpefunksjon for å håndtere dette:

```jsx
// frontend/classifier/index.jsx 

const playCameraStream = () => {
    if (videoRef.current) {
      videoRef.current.play();
    }
  };
```

Knytt deretter denne sammen med ```<video>``` elementet slik at den kalles på når ```onCanPlay``` eventen fyres av.

```jsx
// frontend/classifier/index.jsx 

  <video ref={videoRef} onCanPlay={() => playCameraStream()} id="video" />
```

Nå vil ```playCameraStream()``` funksjonen kalles så snart ```<video>``` elementet er klart. Da vil videostrømmen starte, og vi kan omsider se videostrømmen i browseren. 

Åpne browseren og bekreft at du ser kamerastrømmen spille av. 🎥

Vi har nå en live feed fra kameraet vårt. Neste steg blir å ta enkeltbilder fra denne.

## Ta bilde fra kamerastrømmen.

For å hente ut bildet av videostrømmen skal vi benytte oss av et triks der vi utnytter `<canvas>` elementet.

Ved å benytte oss av metoden `.drawImage()`  som eksponeres i elementets context kan vi tegne et bilde til canvas rett fra videostrømmen. Deretter kan vi bruke `.toBlob()` metoden fra canvas-elementet til å hentet ut dette bildet i råformat, slik at vi kan sende det til API-et for klassifisering. Ved å samtidig gjøre canvas-elementet usynlig, kan vi dra nytte av disse egenskapene ved `<canvas>` elementet uten at noe synes for brukeren på skjermen.

Begynn med å legge til et `<canvas>` element i komponentets return statement.

```jsx
// frontend/classifier/index.jsx 

<canvas id="canvas"></canvas>
```

Opprett også en `ref` for canvas elementet i komponentet, og knytt den til `canvas`-elementet:

```jsx
const canvasRef = useRef();
```

```jsx
<canvas ref={canvasRef} id="canvas"></canvas>
```

For å gjøre det hele litt stiligere, skjuler vi canvas elementet slik at man ikke ser enkeltbildene bli tegnet. Dette gjøres automatisk gjennom de predefinerte CSS-reglene i prosjektet. Hvis du vil se hvordan det *egentlig* ser ut, fjern regelen for `canvas` i `features/classifier/styles.css` og åpne applikasjonen.

Vi skal nå begynne å definere en funksjon for å hente ut bildet med teknikken vi beskrev over.

```jsx
// frontend/classifier/index.jsx 

const captureImageFromCamera = () => {
    const context = canvasRef.current.getContext('2d');

    canvasRef.current.width = window.innerWidth;
    canvasRef.current.height = window.innerHeight;

    context.drawImage(videoRef.current, 0, 0, window.innerWidth, window.innerHeight);

    var data = canvas.toBlob((blob) => {
      // her har vi tilgang til vår blob.
    });
  };
```
La oss raskt gå gjennom hvordan dette fungerer steg for steg.

Her henter vi først en referanse canvas-elementets context ved hjelp av `canvasRef` objektet. Vi trenger kun en todimensjonal context, så vi setter `contextType` til `'2d'` når vi kaller på `getContext()` metoden. 
Vi må også definere canvasets bredde og høyde. For å gjøre dette enkelt setter vi den til å reflektere størrelsen på browservinduet ved hjelp av `window.innerWidth` og `window.innerHeight`.

Nå som vi har en referanse til både videostrømmen og canvas-elementets context, bruker vi deretter `drawImage()` metoden til å tegne et stillbilde bilde fra videostrømmen til canvaset. La oss se på hvordan den fungerer:

```jsx
// frontend/classifier/index.jsx 

  context.drawImage(videoRef.current, 0, 0, window.innerWidth, window.innerHeight);
```

Her sender vi inn referansen til video-elementet som første parameter, slik at `drawImage` kan hente et bilde fra videostrømmen. Deretter setter vi koordinatene for hvor på canvas bildet skal tegnes. Vi ønsker å fylle hele canvaset, så vi setter både X og Y koordinatene til `0`, som vil gjøre at vi begynner å tegne øverst til venstre. Deretter spesifiserer vi bredden og høyden til bildet vi sender inn, og bruker igjen størrelsen på browservinduet til dette. Hver gang denne funksjonen kjører vil det nå tegnes et stillbilde fra kamerastrømmen til canvas. 

For å fullføre tegning til canvas setter vi opp en `ref` slik vi gjorde med video- og canvas-elementet for å holde på bildet. Denne skal vi bruke til å holde på hvert bilde vi tar.

Vi definerer denne øverst i komponentet.

```jsx
// frontend/classifier/index.jsx 

  const imageRef = useRef();

```
Nå har vi et sted å lagre bildet som tas. Verdien i `imageRef.current` oppdateres hver gang vi tar et bilde, slik at den alltid vil holde på det siste bildet vi har tatt.

Vi bruker denne når vi kaller på `.toBlob` metoden på canvaset, og setter `imageRef.current` til å holde på blob-en vi får her.

```jsx
// frontend/classifier/index.jsx 

   canvas.toBlob((blob) => {
      imageRef.current = blob;
    });
```

Nå gjenstår det bare å sende dette bildet til API-et.

## Gjør en klassifisering av bildet.

API-et har endepunktet `/classify` som tar i mot et POST-request med et bilde, og returnerer en klassifisering.
Vi vil gjerne oppnå en "realtime" klassifisering, der vi kontinuerlig tar bilder og sender til API-et, og skal derfor sende ett bilde i sekundet for klassifisering i backend.

Vi kunne her brukt den innebygde JavaScript funksjonen `setInterval` til å oppnå dette. Denne kan derimot være litt forvirrende i starten når man skal bruke den med funksjonskomponenter i React. For å forenkle dette skal vi ta i bruk en custom hook som vi har lagt ved i prosjektet, nemlig [`useInterval()`](https://overreacted.io/making-setinterval-declarative-with-react-hooks/). Denne er i realiteten en wrapper rundt setInterval som er skreddersydd for bruk med funksjonskompontener i React.

Selve funksjonen er allerede satt opp i `Classifier` komponentet. All kode vi kjører inne i den vil kontinuerlig gjentas basert på intervallet vi sender inn i millisekunder. Denne intervallen er på forhånd satt `1000ms` (1 sekund).

```jsx
// frontend/classifier/index.jsx 

  useInterval(async () => {
    // Kode du skriver her vil kjøre en gang i sekundet.
  }, 1000);
```

For å teste dette kan vi forsøke å logge ut noe i konsollen her.

```jsx
// frontend/classifier/index.jsx 

  useInterval(async () => {
    console.log("Hei");
  }, 1000);
```

Om du nå åpner appen og trykker F12, vil du se at meldingen "Hei" logges til konsoll en gang i sekundet.

La oss gjøre om dette til å heller sende et bilde for klassifisering hvert sekund.

```jsx
// frontend/classifier/index.jsx 

  useInterval(async () => {
    captureImageFromCamera();

    if (imageRef.current) {
      const formData = new FormData();
      formData.append('image', imageRef.current);

      const response = await fetch('/classify', {
        method: "POST",
        body: formData,
      });

      const text = await response.text();

      console.log(text);
    }
  }, 1000);
```

Vi begynner med å kalle på funksjonen som tar et bilde fra kameraet og legger det i ```ìmageRef.current```.
Deretter sjekker vi at det finnes et bilde der før vi forsøker å sende det til API-et.

For å sende den rå bildefilen til klassifisering lager vi et nytt ```FormData``` objekt. FormData API-et gir oss en enkel og brukervennlig måte å opprette key-value par for http-requests. Her legger vi bildet i FormData objektet med nøkkelen `image`. 

Deretter bruker vi ```Fetch```-apiet til å gjøre en POST request, med ```formData``` objektet vårt som body. Kallet til ```fetch``` vil returnere et promise, som resolver til responsen fra API-et. Denne lagrer vi foreløpig i variabelen ```response```.

For å hente ut klassifiseringen så kaller vi funksjonen `.text()` på respons-objektet, som lar oss hente ut teksten i svaret fra backend.

Hvis du nå åpner appen vil du se resultatet at vi hvert sekund logger resultatet av klassifiseringen i konsollen.

La oss heller sette resultatet i komponentets state, slik at vi kan rendre dette til skjermen hver gang en ny klassifisering er klar.

## Visning av klassifisering 

Vi gjør dette med `useState()` hooken, og setter den opp øverst i komponentet.

```jsx
// frontend/classifier/index.jsx 

const [result, setResult] = useState();

```
Med denne kan vi ved hjelp av `setResult` angi en verdi som skal settes i komponentets state. Denne verdien vil da være tilgjengelig gjennom `result`, som vi deretter kan rendre til skjermen for å vise resultatet til brukeren. Hver gang vi kaller på `setResult` for å oppdatere resultatet, vil komponentet rendre på nytt, og den nye verdien vil bli satt i komponentets tilstand.

```jsx
// frontend/classifier/index.jsx 

  useInterval(async () => {
    captureImageFromCamera();

    if (imageRef.current) {
      const formData = new FormData();
      formData.append('image', imageRef.current);

      const response = await fetch('/classify', {
        method: "POST",
        body: formData,
      });

      if (response.status === 200) {
        const text = await response.text();
        setResult(text);
      } else {
        setResult("Error from API.")
      }

    }
  }, 1000);
```

For at klassifiseringen skal bli synlig for brukeren gjenstår det bare å vise verdien fra `result` til skjermen.
Vi legger til et `<p>`-element i komponentets return statement, og rendrer `result` i dette.

```jsx
// frontend/classifier/index.jsx 

<div className="video-container">
  <video
    id="video"
    ref={videoRef}
    onCanPlay={(event) => playCameraStream(event)}
  />
    <p className="result-text">Currently seeing: {result}</p>
  <canvas ref={canvasRef} id="canvas"></canvas>
</div>
```

Nå kan vi åpne siden, og vi ser klassifiseringen oppdatere seg i sanntid hver gang vi får et svar fra API-et.

## Oppsummering

Med dette er vi i mål!

Vi har nå laget en enkel applikasjon for klassifisering av bilder (nesten) i sanntid, ved hjelp av React og Flask. 🐱‍👤

Hele den ferdige applikasjonen ligger tilgjengelig på branchen `completed` i repoet dersom du ønsker å sammenligne med din egen kode. 