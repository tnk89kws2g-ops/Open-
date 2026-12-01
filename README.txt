WALLET APP (crypto wallet, built from mockup IMG_6359)
=======================================================

FILES
- index.html     App shell
- style.css      All styling (light theme, matches the Home screen)
- script.js      App logic, screens, live prices and logos
- manifest.json  Lets you install it on your phone's home screen
- README.txt     This file

HOW TO RUN
1. Keep all files together in one folder.
2. Open index.html in a browser (a phone-sized window looks best),
   or host the folder anywhere (GitHub Pages, Netlify, etc.).
3. You need an internet connection for real prices and logos.

INSTALL ON YOUR PHONE
- iPhone (Safari): Share > Add to Home Screen
- Android (Chrome): menu > Install app / Add to Home screen
Hosting the folder online works best for this.

SCREENS
- Wallet (home): exact copy of your mockup - balance, Top up, More,
  Copy trading card, Spot list.
- Discover (compass tab): searchable list of coins, live price + 24h change.
  Tap a coin for its page: big price that follows your finger on the
  chart, sliding 1H-ALL range switch, your balance card, snapshot bars
  (24h range, distance from all-time high, supply released), market data,
  history, links, and a bottom bar with Buy / Sell / More (Send, Receive, Swap).
- Activity (chat bubble tab): your transaction history.
- Copy trading (bubble-with-plus tab): top traders, Copy / Copying toggle.
- Top up: keypad to add USD to your balance.
- More: Send, Receive (copyable deposit address), Swap (0.5% fee).
- Bell: Notifications.  Avatar: Profile (Receive, Currency, Reset wallet).

COINS
Ethereum, BONK, PEPE, Solana, Bitcoin, Tether, XRP, Dogecoin, BNB.
Logos, prices, 24h change and 7-day charts come from the CoinGecko
public API and refresh every minute. If you are offline, prices show
a dash and Buy / Sell / Swap are blocked until prices load.
To add a coin, add a line to the C list at the top of script.js
(CoinGecko id, symbol, name, logo path).

IMPORTANT
This is a demo. Balances, transactions and copy-trading choices are
simulated and saved only on your device (localStorage). Top up does not
take a real payment, Send does not move real coins, and the deposit
addresses and trader names are placeholders. A real product needs a
backend, wallet key management and a payment provider.
Reset wallet (Profile) clears all saved data.

MOTION
- Every button squishes when pressed and jiggles back when released.
- Pages slide in from the right (home shifts back underneath) and can be
  dragged away from the left edge. Pop-ups rise from the bottom, fade the
  background, and can be dragged down to close.
- Tabs slide, the nav highlight glides, the balance counts up, numbers
  pop on the keypad, errors shake the button.
- The app scrolls inside its own container with the scroll bar hidden.

NOTES
- The status bar (time, signal, battery) is your phone's own.
- Fonts use the system font (SF Pro on iPhone).
