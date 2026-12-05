# v23 – planlösning

Interaktiv planritning över lägenheten (undervåning och ovanvåning) med lager för ombyggnadsidéer.

Öppna `index.html` i en webbläsare. Allt ligger i den filen: planens text finns i blocket
`<script type="text/plain" id="plandata">`, och resten är ritmotorn.

- **Lager**: Undervåning och Ovanvåning är våningar. Ändringar (WC2, Sovrum3_Stor, Sovrum3_90, Sovrum3_WC1, Sovrum3_Ruff, WC1, Kök, Köksö, TaBortGN, FastGarderobNere, TaBortGU) slås på och av var för sig; Sovrum3_Stor, Sovrum3_90, Sovrum3_WC1 och Sovrum3_Ruff är alternativ, bara en av dem kan vara på, och likaså Kök och Köksö. Köksö ger hallen en nisch för kyl och frys, så hallens väggnummer ändras; kombinationslagren Köksö_… gör om WC2:s och Sovrum3-lagrens ändringar av hallen. TaBortGN behåller bara GN:s del med skjutdörren och ger resten till hallen (Hall.4 blir 0); kombinationslagren TaBortGN_… är gjorda med skript ur respektive lagers hall. WC1 gör WC1 till Garderob2 utan dörr och vägg mot hallen.
- **Visa**: dörrar/fönster/öppningar, inredning, rumsnamn, mått och rutnät. Möbler ritas bara i Möblering.
- **Att göra** (kräver inloggning): tavla med kolumnerna Att göra, Pågår och Klart. Ordningen kan vara egen, högst brådska överst eller viktigast överst; valet delas av alla (Firestore `installningar/todo`), och inom samma nivå gäller den egna ordningen. Lappar har rubrik (krav) och frivilligt emoji, vikt, brådska, deadline, ägare, rum, etiketter och beskrivning i Markdown. Dra lappar mellan kolumner; filtrera på rum, ägare och etikett. Ligger i Firestore-samlingen `lappar`; ägare väljs bland dem som får skriva.
- **Inspiration** (kräver inloggning): egna bilder per rum eller osorterade. Kopiera en bild (t.ex. på Pinterest) och klistra in med Ctrl+V; rum väljs i sidomenyn eller i planen (som i Bilder, kan döljas). Bilden krymps i webbläsaren (högst 1600 px, WebP) och läggs i det valda rummet. Varje bild har tumme upp/ner per person, kommentar, källa och rum. Uppgifter och en liten bild ligger i Firestore-samlingen `inspiration`, den stora bilden i `inspirationBild` (inget Firebase Storage).
- **Kalkyl**: poster, tillval och texter ligger i Firestore-dokumentet `kalkyl/data` och hämtas efter inloggning; sidan innehåller inga siffror. Valda tillval, buffert och ROT sparas i webbläsaren.
- **Behörighet**: Planlösning, Bilder och Dokument är öppna för alla. Övriga flikar (Möblering, Kalkyl och nya flikar) kräver inloggning med behörighet.
- **Länkar**: varje vy har en egen adress, t.ex. https://vasav23.web.app/todo. Vyerna heter `plan`, `furniture` (Möblering), `todo`, `budget` (Kalkyl), `images`, `documents` och `inspiration`. Det som är öppet syns också i adressen: `/todo/<lapp-id>`, `/images/kok`, `/documents/stadgar` och `/inspiration/kok/<bild-id>`. Utan sökväg visas den vy som var vald senast. Adresserna fungerar bara på Firebase Hosting, inte när `index.html` öppnas lokalt.
- **Möblering** (väljs i rubriken, kräver inloggning): namngivna möbleringar per rum som kryssas i, gärna flera i samma rum. En möblering kan kräva att lager är på eller av. Redigera: lägg till möbler, dra dem, vrid 90°, Spara eller Spara som. Möbleringarna ligger i Firestore-samlingen `moblering` och delas; vilka som är ikryssade sparas i webbläsaren. Möbler i plantexten (`möbel …`) ritas inte. Krockar mellan möbler visas bara här.
- **Redigera plan**: ändra texten direkt i sidan. Ändringar sparas lokalt i webbläsaren.
- **Skriv ut**: skriver ut allt som är valt under Lager och Visa på A4, i största skalan av 1:50, 1:100 och 1:200 som får plats, med skalstock.
- **Kopiera bild**: lägger planen som PNG på urklipp.
- **Bilder** (väljs i rubriken): originalplanen per våning; klicka på ett rum för att bläddra bland bilderna i `bilder/` (annonsens i `bilder/notar/`, egna i `bilder/egna/`).
- **Dokument**: mäklarens bostadsbeskrivning, mätbevis och planritningar samt föreningens årsredovisning, stadgar, energideklaration och underhållsplan. Filerna ligger i `dokument/`.

Formatet beskrivs överst i plantexten.

## Firebase

Sidan ligger på https://vasav23.web.app (Firebase Hosting, projekt `vasav23`). Publicera med `firebase deploy`.

- **Logga in** (i sidomenyn): Google-inloggning. Behörigheten styrs av `firestore.rules`: ägaren står i reglerna,
  övriga i Firestore-dokumentet `config/roller` som `{ skriv: [...], las: [...] }` med e-post i små bokstäver.
  Den som inte står med kommer inte åt något i databasen.
- **Planen i databasen**: inloggad med läsrätt hämtas planen från Firestore-dokumentet `planer/plan` och följs, så
  ändringar från andra ritas direkt. Med skrivrätt sparar **Spara** i Redigera plan. Finns inget dokument skapas det
  av planen i sidan. Ändras planen i `index.html` läses den in med "Återställ till inbyggd plan" och sedan Spara.
