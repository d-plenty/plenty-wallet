# Household check: org.plentysoftware.wallet.debug

## Problems

- Reinstall: 2 devices for this app are on the server
- Leave and join again: no Plenty Connect page in Settings

## Plenty Connect app first


![Plenty Connect app: joined](shots/001-plenty-connect-app-joined.png)  
Plenty Connect app: joined

- the Plenty Connect app joined the test household


## light


![light: first open 1](shots/002-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/003-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/004-light-first-open-3.png)  
light: first open 3

![light: main screen](shots/005-light-main-screen.png)  
light: main screen

![light: main screen: From your old phone (card), Card](shots/006-light-main-screen-from-your-old-phone-card-card.png)  
light: main screen: From your old phone (card), Card

- light: main screen: opened From your old phone (card), Card

![light: main screen: From your old phone (card), Card > Star it (changed)](shots/007-light-main-screen-from-your-old-phone-card-card-star-it-chan.png)  
light: main screen: From your old phone (card), Card > Star it (changed)

![light: main screen: From your old phone (card), Card > Edit](shots/008-light-main-screen-from-your-old-phone-card-card-edit.png)  
light: main screen: From your old phone (card), Card > Edit

![light: tab Add](shots/009-light-tab-add.png)  
light: tab Add

![light: settings](shots/010-light-settings.png)  
light: settings

![Settings > Showing a card, Stacked like a wallet](shots/011-settings-showing-a-card-stacked-like-a-wallet.png)  
Settings > Showing a card, Stacked like a wallet

- Settings > Showing a card, Stacked like a wallet: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_BVTWi6hq.", "removed", null], ["Work phone", "dev_iSq7HyNZ.", "on", null], ["Google sdk_gphone64_x86_64", "dev__kTklnck.", "on", null]], "records": {"wallet": {"dev__kTklnck.": 1, "dev_iSq7HyNZ.": 1}}}

![reinstalled: first open 1](shots/012-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/013-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/014-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/015-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_BVTWi6hq.", "removed", null], ["Work phone", "dev_iSq7HyNZ.", "on", null], ["Google sdk_gphone64_x86_64", "dev__kTklnck.", "removed", "dev_gr5e_jStyCbG"], ["Google sdk_gphone64_x86_64", "dev_gr5e_jSt.", "on", null]], "records": {"wallet": {"dev_gr5e_jSt.": 1, "dev_iSq7HyNZ.": 1}}}

![reinstalled: main screen](shots/016-reinstalled-main-screen.png)  
reinstalled: main screen
# The test household

- Declan (admin): the app on the emulator joins as him.
- Sam: shares a calendar (Sam's footy), a note (Holiday ideas) and a list (Camping gear) with Declan, can edit;
  keeps a diary note and a text to himself (Declan must not see them).
- The household: Family calendar (with Dinner at Nan's), School terms (a calendar link, from the server),
  Groceries list, a Wi-Fi note (view only), Aunty May (a family contact), a library card in Wallet.
- Declan's old phone (removed from the server): one of each thing for every app, "From your old phone (…)". They must come back.
- Declan's work phone (still on the server): one of each, "From your other phone (…)". They stay that phone's.

## Server log
```
plenty-connect: not set up yet. Open the web page and use this setup code: TEST-HOUS-EHLD
Plenty Connect 0.11.0 on port 8787, data in /tmp/household-L2nDhb
```
