# Household check: org.plentysoftware.wallet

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

![Settings > Groups, Shopping, Tickets, ID, Fuel](shots/012-settings-groups-shopping-tickets-id-fuel.png)  
Settings > Groups, Shopping, Tickets, ID, Fuel

- Settings > Groups, Shopping, Tickets, ID, Fuel: opened a new screen or dialog

![Settings > Pass updates, On Wi-Fi](shots/013-settings-pass-updates-on-wi-fi.png)  
Settings > Pass updates, On Wi-Fi

- Settings > Pass updates, On Wi-Fi: opened a new screen or dialog

![Settings > Widget and shortcuts](shots/014-settings-widget-and-shortcuts.png)  
Settings > Widget and shortcuts

- Settings > Widget and shortcuts: opened a new screen or dialog

![Settings > Make it yours](shots/015-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Accessibility](shots/016-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

![Settings > Language and region](shots/017-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

![Settings > Reminders](shots/018-settings-reminders.png)  
Settings > Reminders

- Settings > Reminders: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/019-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Plenty Connect](shots/020-settings-plenty-connect.png)  
Settings > Plenty Connect

- Settings > Plenty Connect: opened a new screen or dialog

![Settings > Your data](shots/021-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

![Settings > Import and export](shots/022-settings-import-and-export.png)  
Settings > Import and export

- Settings > Import and export: opened a new screen or dialog

- Settings > Import and export > Import: opened another app (com.google.android.documentsui)

![Settings > Import and export > Export](shots/023-settings-import-and-export-export.png)  
Settings > Import and export > Export

- Settings > Import and export > Export: opened a new screen or dialog

![Settings > Recycle bin](shots/024-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/025-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/026-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

![Settings > Advanced](shots/027-settings-advanced.png)  
Settings > Advanced

- Settings > Advanced: opened a new screen or dialog

- Settings > Help: opened another app (com.android.chrome)

![Settings > About](shots/028-settings-about.png)  
Settings > About

- Settings > About: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_ABshRWzn.", "removed", null], ["Work phone", "dev_iz8Jqmks.", "on", null], ["Google sdk_gphone64_x86_64", "dev_FKHBD4yN.", "on", null]], "records": {"wallet": {"dev_FKHBD4yN.": 1, "dev_iz8Jqmks.": 1}}}

![reinstalled: first open 1](shots/029-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/030-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/031-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/032-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_ABshRWzn.", "removed", null], ["Work phone", "dev_iz8Jqmks.", "on", null], ["Google sdk_gphone64_x86_64", "dev_FKHBD4yN.", "removed", "dev_R1Iui99spGaU"], ["Google sdk_gphone64_x86_64", "dev_R1Iui99s.", "on", null]], "records": {"wallet": {"dev_R1Iui99s.": 1, "dev_iz8Jqmks.": 1}}}

![reinstalled: main screen](shots/033-reinstalled-main-screen.png)  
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
Plenty Connect 0.11.0 on port 8787, data in /tmp/household-J99URF
```
