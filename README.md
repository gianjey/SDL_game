# SDL_game

Un piccolo gioco in C++ con SDL2, costruito un capitolo alla volta seguendo il libro *SDL Game Development* di Shaun Mitchell.

Il codice è di velaro, che lo ha compilato su Windows 10 con Visual Studio 2017; questo repository ne è una copia.

Ogni cartella `ChapterN` è un progetto completo di Visual Studio e contiene il gioco com'è alla fine di quel capitolo.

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
| `Chapter7.1` | Sfondo a tessere da una mappa di Tiled (`map1.tmx`) | `Level`, `LevelParser`, `Layer`, `TileLayer` |

La cartella `assets` in cima al repository raccoglie le immagini usate nei capitoli.

## Gli stati del gioco

Dal capitolo 5 il gioco è una macchina a stati:

![Stati del gioco e passaggi tra l'uno e l'altro](docs/img/stati.png)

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

- I progetti cercano le librerie in `C:\SDL\lib` (`SDL2.lib`, `SDL2main.lib`, `SDL2_image.lib`); in `Chapter7.1` anche `zlibwapi.lib`, con le intestazioni di zlib in una cartella personale dell'autore. I percorsi si cambiano nelle proprietà del progetto.
- I progetti sono per gli strumenti v141 (Visual Studio 2017): con una versione più recente Visual Studio propone di aggiornarli.
- Le DLL necessarie all'esecuzione (`SDL2.dll`, `SDL2_image.dll` e quelle dei formati immagine) sono già nella cartella di ogni capitolo.

Aprire `ChapterN/SDL_game.sln` e avviare.

## Prove

Il progetto non è stato compilato per scrivere questa documentazione: sul computer usato mancano le librerie di sviluppo di SDL2. La descrizione viene dalla lettura del codice e della cronologia dei commit; per questo non ci sono immagini del gioco in esecuzione, ma solo le immagini già presenti nel repository e lo schema degli stati.
