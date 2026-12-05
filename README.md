# Brilliant Chess

Chess with real cartoon animals, in the browser. Elephant = rook, horse = knight, camel = bishop, soldiers = pawns, and every piece is armed. Captures play a short muzzle-flash animation with generated sound.

**Play:** https://vishalbadri084-ak47.github.io/brilliant-chess/

## Modes

- **Play vs Computer** - three levels (easy, medium, hard), play gold or dark.
- **Play with a Friend** - create an invite link, send it to a friend, and you both play live from your own phones or computers. No accounts, no installs: the link opens the game and connects you live over secure websockets (MQTT on a free public broker).

## Board themes

Pick from 5 themes: Forest, Classic, Ocean, Midnight, and the original Warzone battlefield. The host's theme syncs to the friend when the game starts.

## Tech

Single `index.html`. No build step, no dependencies at runtime beyond the MQTT.js client CDN. All piece art is original inline SVG. Sounds are generated live with the Web Audio API. The chess engine is our own small alpha-beta search and supports castling, en passant, promotion, check, checkmate and stalemate.

## License

MIT. Art, engine and sounds are original to this project (Brilliant Benius).
