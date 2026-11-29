# Black Friday Card Skimmers Went Mobile: How to Protect Your Card at Checkout

> In the week before Black Friday 2026, a card-skimming script was found on the checkout pages of five well-known stores — Lascana, Samsonite, American Tourister, Revolve, and FWRD. It copied shoppers' card details as they typed them and sent them out over a channel most security tools don't watch. Here's what happened, why it was hard to spot, and the five habits that protect you at any checkout.

Reviewed: November 29, 2026

## What happened

Security researchers at InfoHawk reported on November 27, 2026 that a card-skimming script had been planted on the online stores of Lascana, Samsonite, American Tourister, Revolve, and FWRD in the week before Black Friday. All five had the script removed on November 24 or 25, after InfoHawk notified them.

The script was built to take a card number, expiry date, and security code, along with the shopper's name, address, phone, and email — and send them to the attackers as the shopper typed them into the payment form. It did this *before* the store checked the payment, so a card could be stolen even if the order was declined or cancelled, and nothing would look wrong to the shopper. Researchers watched it work on one site, Lascana, where it sent their test card's details to a third party. Across all five sites, they do not know how many — if any — real shoppers' details were captured.

## Why this one was harder to catch

Three things made it unusual. It ran only on small or touch screens and only on checkout pages, so a desktop check of the same store would see nothing. It got in through trusted third parties — an altered marketing pixel on Lascana, an edited cookie-banner setting on Samsonite and American Tourister, and an altered file on Revolve's own content delivery network — not through the stores' own checkout code. And it smuggled the data out over WebRTC, the browser technology behind video calls, routed through Cloudflare's relay service so it blended in with ordinary video-call traffic. Most security monitoring watches ordinary web requests far more closely than WebRTC channels, so the theft was harder to notice.

## The five habits that actually protect you

You can't audit a store's checkout code, and you shouldn't have to. These five habits protect your money regardless of which site is compromised:

**1. Pay with a credit card, not a debit card.** This is the single highest-value habit. Under US federal law, your liability for unauthorized credit card charges is capped at $50, and is generally zero if only your card number was stolen — as in a skimming attack like this one. Debit cards have weaker protections that depend on how quickly you report the problem, and a stolen debit card number can drain money straight out of your checking account while you dispute it. If you only have a debit card, consider getting a no-annual-fee credit card used solely for online shopping and paid off in full each month.

**2. Use a payment wallet or a virtual card number when you can.** Apple Pay, Google Pay, and PayPal pass the store a one-time token instead of your real card number — there is nothing to skim. Several card issuers also let you generate a virtual card number for a single store or a single purchase. If a virtual number is stolen, it is useless anywhere else.

**3. Check your statements the same week you shop.** The researchers' advice is simple: look for charges you don't recognize, especially on debit cards, and call your bank or card issuer right away if you find one. Set up transaction alerts (a text or push notification for every charge) so a fraudulent purchase reaches you within minutes instead of at the end of the month. If you do dispute a charge, follow up in writing within 60 days of the statement that shows it.

**4. Don't save your card on the store.** Saving a card is convenient, but it means the number sits in the store's systems and is re-entered automatically on future visits. Typing it fresh each time is a small friction that limits how much a single compromised checkout can take — and it pairs well with habit 2, since wallets autofill without exposing the number.

**5. If you shopped at an affected store, check — don't panic.** If you bought from Lascana, Samsonite, American Tourister, Revolve, or FWRD on a phone in the week before Black Friday 2026, review the statements for the card you used and watch for charges you don't recognize. The script was removed before Black Friday, and it is not known whether any real shoppers' details were captured. If anything looks wrong, call your issuer, report the fraud, and ask for a new card number. That's the whole response — no password resets or account closures are needed for a card-number theft.

## The bottom line

You can't tell from the outside whether a checkout page is clean — this skimmer hid from desktop scans, arrived through trusted vendors, and exfiltrated data over a video-call channel. So don't try to out-inspect the store. Pay with credit, use a wallet or virtual number, and check your statements. Those three habits make a skimmer's haul worthless to the people running it, whichever store they hit next.
