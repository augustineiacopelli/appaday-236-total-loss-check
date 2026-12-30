# Total Loss Check (AppADay 236)

Compare an insurer's payout for your totaled car with similar cars for sale, and write a counter letter if the offer is low.

**Live:** https://augustineiacopelli.github.io/appaday-236-total-loss-check/

## How it works

1. Enter your car and the offer, broken into parts or as one number. A VIN can fill in the year, make, model and trim.
2. Find similar cars for sale through your own Car Scout (AppADay 230), or add them by hand. Each price is adjusted for mileage and options, and weak matches are flagged. Cars from the insurer's report are kept in a separate list.
3. With three or more of your cars, see the range, the middle value and the gap, including tax, fees, deductible and salvage.
4. Check the insurer's report for common mistakes.
5. Edit, copy, share, print or download the letter, and read the next steps.

If there is still a loan on the car, enter the payoff to see what the lender gets, what is left for you and any amount still owed, plus steps for GAP coverage.

"Try a sample claim" loads made-up numbers and saves nothing.

## What to know

- The verdict compares vehicle values. An offer within 3% of the middle, or above it, is called in line. The 3% is this app's own judgment, as are the 30,000 mile and 60 day weak-match flags.
- The mileage rate starts at $0.06 a mile, which is only a starting guess.
- Listing prices are asking prices, not sale prices.
- Kansas notes paraphrase K.A.R. 40-1-34. For other states the wording is general and cites no law.
- This is general information, not legal advice or an appraisal. It does not judge whether a car should have been declared a total loss.
- Similar free tools exist, such as the Total Loss Offer Checker from Wheels Accident Advice.

## Privacy

No account, no AI. Your claim is stored in your browser. If you turn on sync in Settings, a copy (and your Car Scout link) is also kept in your own Google Drive through the AppADay Sync script, and "Copy link for another device" connects a phone or second computer. Two things are sent out, only when you tap their buttons. Look up this VIN sends the VIN to the free NHTSA vPIC decoder. Find cars for sale sends the year, make, model, ZIP and distance to your own Car Scout script, which asks Auto.dev. Listings from [Auto.dev](https://auto.dev). Backup and restore are in Settings.

## Files and tests

`index.html` is the whole app. `node test.js` checks the math.

Part of [AppADay](https://augustineiacopelli.github.io/appaday/).
