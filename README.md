<img src=".github/banner.jpg" alt="Newtronic Banking: a mobile banking prototype drawn as a banknote, with the app's transfer limits, Rp 10.000 and Rp 500.000.000" width="100%">

# Newtronic Banking

A mobile banking prototype in Flutter by Listyo Adi, with the whole path of a transfer built, from login to receipt. It runs on mock data, so you can send as much as you like:

1. Log in as `michaelwilson` (or `michael.wilson@newtronic.com`) with `pass1234`. It is one of the demo users in the mock data.
2. Home shows the balance cards, favorites and recent activity. Start a new transfer from there.
3. Pick one of 20 banks and type an account number. It has to be 12 digits.
4. Enter an amount from Rp 10.000 to Rp 500.000.000, and a note of up to 20 characters.
5. Confirm. You get a receipt with the amount, a Rp 2.500 admin fee and a reference number.

<img src="screenshot/NewtronicBanking.jpg" alt="Newtronic Banking screens" width="100%">

To run it: `flutter pub get`, then `flutter run`. The users, cards, banks and transactions are JSON files in `lib/assets/json`.

**Prototype limits:** transfers are not saved and balances don't change, and the reference number is a fixed sample. Sign Up validates the form without creating an account. The Tracker and Porto tabs are marked "coming soon", and MOVE and QRIS are not connected yet.
