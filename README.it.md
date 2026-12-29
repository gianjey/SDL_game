# SDL_game

[English](README.md) | **Italiano**

Un piccolo gioco in C++ con SDL2, costruito un capitolo alla volta seguendo il libro *SDL Game Development* di Shaun Mitchell.

Il codice è di velaro, che lo ha compilato su Windows 10 con Visual Studio 2017; questo repository è una copia di [kvelaro/SDL_game](https://github.com/kvelaro/SDL_game). Il repository non ha un file di licenza.

Ogni cartella `ChapterN` è un progetto completo di Visual Studio e contiene il gioco com'è alla fine di quel capitolo: la soluzione `SDL_game.sln` e, nella sottocartella `SDL_game`, i sorgenti, le immagini e le DLL.

![Foglio di sprite dell'elicottero del giocatore](assets/helicopter.png)

## I capitoli

| Cartella | Cosa aggiunge | Classi nuove |
| --- | --- | --- |
| `Chapter1` | Finestra SDL e ciclo di gioco | `Game` |
| `Chapter2` | Caricamento e disegno delle immagini, animazione | `TextureManager` |
| `Chapter3.1` | Oggetti di gioco con l'ereditarietà | `GameObject`, `Player` |
| `Chapter3.2` | Polimorfismo: un elenco di oggetti diversi | `Enemy` |
| `Chapter3.3` | Classi base astratte | `SDLGameObject`, `LoaderParams` |
| `Chapter4.1` | Vettori, velocità e accelerazione | `Vector2D` |
| `Chapter4.2` | Mouse | `InputHandler` |
| `Chapter4.3` | Tastiera | |
| `Chapter5.1` | Stati del gioco: menu con Play ed Exit | `GameState`, `GameStateMachine`, `MenuState`, `PlayState`, `MenuButton` |
| `Chapter5.2` | Pausa e game over | `PauseState`, `GameOverState`, `AnimatedGraphic` |
| `Chapter6` | Stati e oggetti descritti in un file XML (`test.xml`) | `GameObjectFactory`, `StateParser`, `MainMenuState`, TinyXML |
| `Chapter7.1` | Sfondo a tessere da una mappa di Tiled (`assets/map1.tmx`) | `Level`, `LevelParser`, `Layer`, `TileLayer` |

Il progetto cresce da 2 file `.cpp` in `Chapter1` a 27 in `Chapter7.1`.

La cartella `assets` in cima al repository raccoglie le immagini usate nei capitoli.

## Gli stati del gioco

Dal capitolo 5 il gioco è una macchina a stati:

![Stati del gioco e passaggi tra l'uno e l'altro](docs/img/stati.png)

Lo schema si legge così: dal menu principale (pulsanti Play ed Exit), Play avvia la partita, con l'elicottero del giocatore e un nemico; Esc apre la schermata di pausa (pulsanti Main menu e Resume); lo scontro con il nemico porta alla schermata di game over (pulsanti Main menu e Restart) nei capitoli 5.2 e 6. `GameStateMachine` tiene gli stati in una pila: la pausa e il game over si aggiungono sopra la partita, il ritorno al menu sostituisce lo stato corrente.

Nel capitolo 7.1 il controllo dello scontro con il nemico è commentato, quindi il game over non scatta.

Dal capitolo 6 gli stati non creano più i propri oggetti nel codice: li leggono da `test.xml`, dove ogni stato elenca immagini e oggetti.

```xml
<PLAY>
    <TEXTURES>
        <texture filename="assets/helicopter.png" ID="helicopter"/>
    </TEXTURES>
    <OBJECTS>
        <object type="Player" x="500" y="100" width="128" height="55" textureID="helicopter" numFrames="4"/>
    </OBJECTS>
</PLAY>
```

`GameObjectFactory` crea l'oggetto giusto a partire dal nome in `type`.

## Comandi

| Tasto | Azione |
| --- | --- |
| Frecce | Muovono l'elicottero |
| Esc | Pausa |
| Invio | Avvia la partita |
| Mouse | Pulsanti dei menu |

## Compilare

Servono Visual Studio con gli strumenti per C++ e le librerie di sviluppo di SDL2 e SDL2_image.

- I progetti cercano le librerie in `C:\SDL\lib` (`SDL2.lib`, `SDL2main.lib`, `SDL2_image.lib`); in `Chapter7.1` serve anche `zlibwapi.lib`, con le intestazioni di zlib in una cartella personale dell'autore. I percorsi si cambiano nelle proprietà del progetto.
- I progetti sono per gli strumenti v141 (Visual Studio 2017): con una versione più recente Visual Studio propone di aggiornarli.
- Le DLL necessarie all'esecuzione (`SDL2.dll`, `SDL2_image.dll` e quelle dei formati immagine) sono già nella cartella di ogni capitolo.

Aprire `ChapterN/SDL_game.sln` e avviare.

## Prove

Il 29 dicembre 2026 le dodici soluzioni sono state compilate in una copia del repository con MSBuild di Visual Studio 2026 (Debug, x86), senza modificare i file di progetto. Alcune impostazioni sono state sostituite dalla riga di comando, perché sul computer usato non ci sono il toolset v141, il Windows SDK 10.0.17763 e la cartella `C:\SDL\lib`: al loro posto sono stati usati il toolset v143 (MSVC 14.44) e il Windows SDK installato. Le intestazioni e le librerie x86 di SDL2 vengono dal pacchetto di sviluppo ufficiale di SDL2 2.28.5; quelle di SDL2_image, che su quel computer non è installato, dalla cartella `External` del repository gameprogcpp_code (SDL2_image 2.0.0); zlib 1.4 è stata compilata dai sorgenti come libreria statica e collegata al posto di `zlibwapi.lib`.

- Tutti e dodici i capitoli si compilano e si collegano senza errori, compreso `Chapter7.1`: ciascuno produce `SDL_game.exe`.
- Il compilatore emette 74 avvisi in tutto (conversioni tra tipi numerici e confronti tra valori con e senza segno); sono stati lasciati come sono.
- Il compilatore ha segnalato un difetto, corretto in questa copia: `MenuState::onEnter` in `Chapter5.1` terminava senza restituire un valore; ora restituisce `true`, come nei capitoli successivi.

Gli eseguibili non sono stati avviati. La descrizione del gioco viene dalla lettura del codice e della cronologia dei commit; per questo non ci sono immagini del gioco in esecuzione, ma solo le immagini già presenti nel repository e lo schema degli stati.
