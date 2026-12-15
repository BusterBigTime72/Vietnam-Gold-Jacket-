# Gold Jacket: live leaderboard website

A small website for the trip. The lads open a link, type their name and the trip code once, then enter scores hole by hole. The leaderboard, Wooden Spoon and odds update live on everyone's phone. No Claude account is needed.

Files:
- `index.html`: the whole site
- `firebase-config.js`: your Firebase project settings (you paste these in)
- `firestore.rules`: who can read and write what (you paste this into Firebase)

It costs nothing: a trip this size fits easily inside Firebase's free plan and Netlify's free plan.

## 1. Create the Firebase project (about 10 minutes)

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. **Add project**, call it `gold-jacket`. You can turn Google Analytics off.
3. **Turn on sign-in:** Build > Authentication > Get started > Sign-in method > **Anonymous** > Enable > Save.
   (Nobody makes an account. Each phone gets an invisible ID, and the trip code decides who's allowed in.)
4. **Create the database:** Build > Firestore Database > Create database.
   - Location: `asia-southeast1 (Singapore)` is fastest from Vietnam.
   - Start in **production mode**.
5. **Set the rules:** in Firestore, open the **Rules** tab, delete what's there, paste the whole of `firestore.rules`, then **Publish**.
6. **Set the codes:** in Firestore, open the **Data** tab > **Start collection**.
   - Collection ID: `secrets`
   - Document ID: `join`
   - Field `code`, type string, value: the trip code you'll send the lads (for example `DANANG-2027`)
   - Field `adminCode`, type string, value: a different code that only you know
   - Save.
7. **Get the settings:** click the gear icon > Project settings > scroll to **Your apps** > click the web icon `</>` > nickname `site` > Register app (leave Firebase Hosting unticked). Copy the values in `firebaseConfig` into `firebase-config.js` and save it.

## 2. Put the site online (about 2 minutes)

1. Go to https://app.netlify.com/drop and sign up for a free account. Without an account, a dropped site is deleted after about an hour.
2. Drag the whole `gold-jacket-site` folder onto the page.
3. You get a link such as `https://something-random.netlify.app`. Under Site configuration you can rename it, for example to `gold-jacket-2027.netlify.app`.
4. Back in Firebase: Authentication > Settings > **Authorized domains** > Add domain > paste your Netlify address without `https://`.

To change the site later, drag the folder onto the site's **Deploys** page in Netlify again.

## 3. Set up the trip

1. Open your link, enter your name and the trip code.
2. Open **Setup**, enter your organiser code, then tap **Load the 10 players from the odds sheet**.
3. Before the trip:
   - Enter par and stroke index for each course from the real scorecards, and tick "confirmed". **Until you do, the points are worked out from a placeholder card.**
   - Add the 2 extra scramble players with Order of Merit unticked.
   - Draw the scramble teams.
4. Send the lads the link and the trip code.

## Bet slip

- Everyone gets a £25 bank (you can change this in House controls). They can back anyone in the Gold Jacket, Wooden Spoon or Scramble colours markets, and split the bank however they like.
- **The price is locked when the bet is placed.** If the price moves while someone has the slip open, they're asked to accept the new one.
- Before any golf is played, Gold Jacket bets are at the prices on your odds sheet. After that, they're at the live model price.
- **House controls** (organiser only, on the Bets tab): open and close the book, set an automatic closing time, change the bank, and void any bet.
  The closing time is checked by Firebase itself, so nobody can get a bet in late by tweaking their phone. Leave the book open after Golf 1 if you want in-play betting.
- **The book** shows the pot (bank × number of punters), every bet, and where the house is exposed.
- **Settlement** is automatic once a market is finished. Dead heats split the stake. If winning bets come to more than the pot, every payout is scaled back to fit, and whatever is left goes to the house.
- The app keeps the book but **doesn't move money**. Settle up in cash or by bank transfer at the farewell dinner.
- Trust level: it's a book among mates. The £25 limit and the price are checked on the phone. Firebase only checks that a single bet isn't bigger than the bank and that the book is open. Everyone can see every bet, so anything odd stands out, and the house can void it.

## Making it feel like an app

- On the first visit, add the site to your home screen. On iPhone, open it in Safari, tap Share, then Add to Home Screen. On Android, use Chrome's menu, then Install app.
- It then opens full screen with its own Gold Jacket icon.
- It still opens with no signal, and scores entered offline are sent when the phone reconnects.

## How the odds work

- Each price comes from 4,000 simulated finishes.
- Every golfer's expected score per round comes from their playing handicap: mean 32 − 0.06 × playing handicap, spread 4.5 + 0.06 × playing handicap, plus a hot or cold week of about 1.5 points per round.
- With no golf played, this reproduces the opening odds sheet to within about 1 percentage point per golfer.
- As scores come in, each golfer's expected rate blends their handicap with how they're actually scoring, with the handicap worth 36 holes of evidence.
- Prices include the 10% margin from the odds sheet.
- "Move" compares against the opening sheet before Golf 2, then against the price before the current round.
- The Wooden Spoon is priced the same way, for the lowest total.
- The scramble colours market assumes the team handicaps make the teams roughly equal, then follows the actual scores.

## Good to know

- **Bad signal on the course:** scores are kept on the phone and sent when it reconnects. The status line under the scorecard says when something is still waiting.
- **Two people entering the same player:** each hole is saved separately, so they only clash if they change the same hole. The last tap wins.
- **Lost or new phone:** open the link again and re-enter the trip code.
- **Someone leaked the trip code:** change `code` in `secrets/join`. People already in stay in, and new people need the new code.
