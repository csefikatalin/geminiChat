# ChatBot építése AI-val

Cél a Gemini nyílvános api végpontjához csatlakozva egy egyszerű, alap chat ablak létrehozása, amin keresztül az AI-val beszélgethetünk.  

## Prompt - ez alapján épült fel a minialkalmazás, kb negyed óra alatt

Szeretnék építeni egy chatbot alkalmazást, és ehhez kérem a segítségedet a teljes architektúra (frontend és backend) megtervezésében és lefejlesztésében az alábbi specifikációk alapján:

### 1. Technológiai háttér és szabványok:

Backend: Node.js (Express keretrendszerrel). A modulrendszer legyen szigorúan CommonJS (require/module.exports).

Frontend: Tiszta JavaScript (Vanilla JS), HTML5 és CSS3. A frontend fájloknál ES6 modulokat használunk (import/export), a HTML-ben type="module" attribútummal.

AI Integráció: A Google Gemini API-t használjuk közvetlen HTTP fetch hívásokkal a backend oldalon. Az API kulcsot biztonságosan, .env fájlból olvassuk be.

### 2. Frontend felépítés (Eseményvezérelt és Moduláris):

Services.js osztály: Felelős a hálózati kommunikációért. Tartalmazzon egy aszinkron sendMessage(message) metódust, ami POST kérést indít a backend felé JSON formátumban, és kezeli a hálózati hibákat.

ChatView.js osztály: Felelős a UI rendereléséért (chat ablak, input mező, küldés gomb) és a DOM manipulációért.

A küldés gombra kattintva (vagy az input mezőben Entert nyomva) ki kell váltani egy egyedi eseményt (CustomEvent) 'sendMessage' néven, amely a detail objektumban átadja a felhasználó üzenetét.

Rendelkezzen egy appendMessage(type, text) metódussal, ami képes külön stílusú (CSS class) buborékot létrehozni a felhasználó (user), a bot (bot) és a rendszerüzenetek (system) számára.

index.js (Belépési pont): Itt példányosítjuk a ChatView-t és a Services-t. Feliratkozik a ChatView konténerén a 'sendMessage' eseményre, és aszinkron módon (async/await) meghívja a Services küldés metódusát, majd a választ visszaírja a UI-ra.

### 3. Backend felépítés (RESTful API + MVC minta):

Olyan struktúrát javasolj, ahol a View réteg maga a különálló frontend, így a backend tisztán a Model-Controller-Route hármasra fókuszál. 

Szerver konfiguráció (server.js): Tartalmazza a szükséges middleware-eket: cors() az eltérő portok közötti kommunikációhoz, és express.json() a beérkező JSON  parsolásához.

Legyen egy GET /api/health végpont az API állapotának ellenőrzésére.

Legyen egy POST /api/chat végpont a chat üzenetek fogadására.

A Model rétegben állíts be a kapcsolatot  a Gemini számára. 
A Controller rétegben kezeljük és validáljuk a frontend felől  beérkezett chat üzenetet, mjad átadjuk a Modellnek. 

