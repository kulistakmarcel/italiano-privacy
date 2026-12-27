---
layout: default
title: Privacy Policy — Italiano
lang: en
description: Privacy policy of the Italiano app.
footer: Italiano — an app for learning Italian.
---

# Privacy Policy — Italiano

**Effective from:** December 16, 2026, section 11: the app is intended for everyone aged 13 and over (previous version December 1, 2026)
**Operator (data controller):** Marcel Kulišťák
**Contact:** italiano.vibe.app@gmail.com
**Česky:** <https://kulistakmarcel.github.io/italiano-privacy/>

---

## 1. Introduction

This policy describes what data the **Italiano** app (“the app”) processes, why, for how long, and what rights you have.
Processing follows Regulation (EU) 2016/679 (GDPR).

The app teaches Italian. **It shows no ads, doesn’t track what you do across other apps, and doesn’t use an advertising
identifier.** It sends anonymous usage statistics only if you allow it (section 2).

## 2. What data we process

- **Profile name** — the text you enter when you create a profile. It can be your real name, but it doesn’t have to be;
  that’s up to you.
- **Learning data** — progress in lessons, scores, points for answers, categories of learned words, and which lessons and
  quizzes you’ve finished.
- **App settings** — automatic reading, reading speed, speech recognition mode (online or phone only), interface
  language, and how the app addresses you (masculine, feminine, or neutral — your choice).
- **Anonymous identifier** — the app signs in to the cloud anonymously (Firebase Anonymous Auth). The identifier is
  random, and until you sign in with an account (next point) it is **not** linked to an email, phone number, or name.
- **Google or Apple account (only if you sign in)** — signing in is optional (Settings → Account) and lets you keep your
  progress on another phone. Your anonymous identifier is then linked to the account, and we store the **email** and the
  **account identifier** from Google or Apple with it. Google also passes on the **name and a link to the profile
  picture** of the account; they are stored with the account, but the app doesn’t use or show them. With Sign in with
  Apple you can choose to **hide your email** — then we only get a relay address from Apple. If you sign in on a phone
  that already has its own progress and the account has different progress, the one you don’t pick is saved as a
  **backup** with your account so you don’t lose it.
- **Access from a school or course** — if your school, course, or another organization arranges access for you (a free
  license, for example), it gives us the **email** you reported to it. We store the name of the organization, the kind of
  access (license or discount, student or teacher), and how long it is valid. We don’t want names or any other data from
  organizations. The app reads only the record for the email you’re signed in with and keeps it on the phone so it can
  show your access offline.
- **Technical data needed for security** — when the app talks to the server, the **IP address** of your device and
  **verification tokens** are processed (Firebase App Check, through Play Integrity on Android and App Attest on iPhone).
  Their only purpose is to keep out anyone who isn’t using our app.
- **Anonymous usage statistics (only with consent)** — if you allow it (the window at startup, or Settings → Privacy and
  data), the app sends event counts to **Google Analytics for Firebase**: a finished Words lesson, Sentence Building
  lesson, or school lesson, a finished day of the daily plan, a finished place in Montelingua (level and number of stars),
  the result of a word review (how many words, how many without a mistake), and the state of your word memory. It doesn’t
  send the profile name, your answers, or any text, it doesn’t use an advertising identifier, and the data isn’t linked to
  your profile. Firebase adds technical details of the device (model, system and app version, country derived from the IP
  address) and a random installation identifier. You can withdraw consent at any time in Settings.
- **Sentences the staff didn’t understand (only with consent)** — if you allow it (the window before your first
  conversation at the Local level, or Settings → Privacy and data), after a conversation in Situations the app sends the
  sentence the character didn’t understand: the text as your phone recognized it or as you typed it, the place, the
  mission, the character’s question, and the app version. **No audio, profile name, or identifier is sent** — the record
  can’t be linked to you. Nothing is sent from the conversation where you say your name and where you’re from. The only
  purpose is to teach the characters to understand more sentences. You can withdraw consent at any time in Settings.

**We process an email only for signed-in accounts and for access arranged by organizations.**
**We don’t process** your phone number, location, contacts, or payment details.

*(Once the app introduces a paid subscription, this policy will be extended with the payment-related data that Google Play
or the App Store processes.)*

## 3. Microphone and speech recognition

The app includes a pronunciation trainer and lets you answer by voice.

- **The microphone turns on only while you hold the button yourself** (the pronunciation button on a word, “Say it” in a
  quiz or a conversation). It never listens in the background.
- The recording goes to the **system speech recognition service** of your phone — Google on Android, Apple on iPhone. The
  service turns it into text, and the app works only with that text.
- **The app doesn’t store the recording, doesn’t send it to our servers, and doesn’t copy it anywhere.** We don’t run any
  servers for audio.
- With **Settings → Speech recognition → “Phone only”**, processing happens entirely on the device and the audio never
  leaves it. This requires the Italian language pack, which you download in your phone’s settings.

**Withdrawing consent.** Use of the microphone is based on your consent, and you can **withdraw it at any time** by
removing the microphone permission in your phone’s settings (Android: Settings → Apps → Italiano → Permissions; iPhone:
Settings → Italiano → Microphone). Withdrawal doesn’t affect the lawfulness of processing before it, and the rest of the
app keeps working as before.

Processing of the recording follows the terms of the provider of the system service:
Google — <https://policies.google.com/privacy>, Apple — <https://www.apple.com/legal/privacy/>.

## 4. Purpose and legal basis

| What | Why | Legal basis (GDPR) |
|---|---|---|
| Storing progress on the device and backing it up to the cloud | so the app works, remembers where you stopped, and you don’t lose your progress when you replace or restore your phone | **Art. 6(1)(b)** — performance of a contract (providing the service you asked for by installing and using the app) |
| Processing your voice | so we can evaluate your pronunciation | **Art. 6(1)(a)** — consent, which you give by holding the button and by the system microphone permission |
| Verification tokens and IP address | to keep out anyone who isn’t using our app | **Art. 6(1)(f)** — legitimate interest in protecting the service against misuse and unauthorized access |
| Anonymous usage statistics | so we know which parts of the app people use and finish, and can improve it | **Art. 6(1)(a)** — consent (window at startup, withdrawal in Settings) |
| Sentences the staff didn’t understand | to teach the characters in Situations to understand more sentences | **Art. 6(1)(a)** — consent (window before the first conversation at the Local level, withdrawal in Settings) |
| Signing in with a Google or Apple account | so you have your progress on another phone and can load it after replacing your phone | **Art. 6(1)(b)** — performance of a contract (the service you ask for by signing in) |
| Record of access from an organization | so we can give you the access you asked for through your school or course | **Art. 6(1)(b)** — performance of a contract (the access you ask for by reporting your email to your organization) |

## 5. Where the data is stored

- **On your device** — the primary storage.
- **In the cloud** through **Google Firebase (Cloud Firestore)**, in the **`eur3` region (European Union)** — a backup of
  your progress under an identifier (anonymous, or linked to an account), and records of access from organizations.
- **Firebase Authentication** (anonymous sign-in and, for signed-in users, the email and Google or Apple account details)
  runs on Google infrastructure in the **United States** — see section 7.
- **Lists from organizations** (files with emails used to create access records) are stored only with the operator,
  outside the app and outside the cloud.

## 6. Recipients and processors (third parties)

- **Google (Firebase)** — Cloud Firestore (database), Firebase Authentication (anonymous sign-in and account sign-in),
  Firebase App Check (protection against misuse of the app), Google Analytics for Firebase (anonymous statistics, only
  with consent); sentences the staff didn’t understand are in Cloud Firestore (only with consent).
  <https://policies.google.com/privacy>
- **Google or Apple (account sign-in)** — when you sign in, they verify your account and pass the app the data listed in
  section 2. Apple: <https://www.apple.com/legal/privacy/>
- **Google or Apple (speech recognition)** — depending on the platform and your settings; see section 3.

These parties act as **processors** and process data under their contractual terms.

The fonts used in the app are part of it and **aren’t downloaded from anywhere** — the app makes no calls for the sake of
its looks.

## 7. Transfers outside the EU

**Learning data** (profile name, progress, settings) is stored in the Cloud Firestore database in the **European Union**
and doesn’t leave the EU in normal operation.

A transfer to the **United States** does happen for these parts of the service:

- **Firebase Authentication** — the service that issues your anonymous identifier and, for signed-in users, keeps the
  email and account details **doesn’t offer a choice of region** (unlike the database). We therefore can’t guarantee that
  sign-in data (identifier, IP address, and for signed-in users the email and account details) is processed in the EU,
  and you should expect it to be transferred to the US. This applies to every launch of the app, not only to exceptional
  situations.
- **Firebase App Check** — verification tokens.
- **Google Analytics for Firebase** — anonymous usage statistics, only if you allowed them.
- **Speech recognition in online mode** — the recording is processed by Google or Apple on their own infrastructure.
  Switching to “Phone only” (Settings → Speech recognition) prevents this transfer completely.

**Safeguards for the transfer (Art. 46 GDPR).** The recipient is Google LLC, which is certified under the **EU-U.S. Data
Privacy Framework** (for which the European Commission issued an adequacy decision in 2023). Google also applies the
**standard contractual clauses** approved by the European Commission. Details: <https://business.safety.google/privacy/>
and <https://www.dataprivacyframework.gov/>.

## 8. Retention and deletion

We keep your data **until you delete it yourself**. We don’t automatically delete inactive accounts — the app doesn’t
hold your progress for a fixed period, but it doesn’t throw it away on its own either.

**Exception — sentences the staff didn’t understand:** we delete them after processing, after **12 months** at the
latest. They aren’t linked to your profile, so we can’t find or delete them one by one; once you withdraw consent, no
more sentences are sent.

**Exception — anonymous statistics:** events in Google Analytics are deleted automatically, after **14 months** at the
latest. Because they aren’t linked to your profile, we can’t find or delete them one by one. When you withdraw consent or
delete your account, the statistics identifier on your phone is deleted and no more events are sent.

**Exception — record of access from an organization:** it is valid until the date set by the organization. We delete it
when the organization removes you from its list, **12 months after it expires** at the latest, or earlier at your
request. Deleting your account in the app doesn’t delete this record (it belongs to the organization’s list); write to us
and we’ll delete it.

**Deleting in the app:** the **Profile** tab → **“Delete account and data”**; signed-in users can also use
**Settings → Account → “Delete account and data”**. This permanently removes the local data, the document with your
progress in the cloud database, the backup of progress from sign-in, and the account (anonymous, or the Google or Apple
account). For a signed-in account, the app asks you to sign in again before deleting, so nobody else can delete the
account, and for an Apple account it also removes the link between the app and your Apple ID. Cloud data is deleted
first — if that fails, the app tells you and deletes nothing locally either, so you never end up with “deleted locally,
still in the cloud.”

**Signing out** (Settings → Account → “Sign out”) deletes neither the account nor the progress; the progress stays saved
with the account and loads when you sign in again.

**Note:** uninstalling the app doesn’t delete the cloud data. To be sure, use “Delete account and data” first.

**Deleting on request:** if you no longer have the app installed or deleting didn’t work, write to
**italiano.vibe.app@gmail.com** and we’ll delete the data, within 30 days at the latest. If you signed in with an
account, its email is enough. Without sign-in we can’t find your data in the database, so please tell us when and on
which device you used the app.

## 9. Your rights (GDPR)

You have the right to:

- **access** your data,
- have inaccurate data **corrected**,
- have it **erased** (“right to be forgotten”) — directly in the app with “Delete account and data,”
- **restrict** processing and **object** to it,
- data **portability**,
- **withdraw consent** to voice processing (section 3) and to anonymous statistics (Settings → Privacy and data).

To exercise your rights or ask a question, contact us at the email in section 14. You also have the right to lodge a
complaint with the Czech **Office for Personal Data Protection** (<https://uoou.gov.cz>).

## 10. Automated decision-making

The app **doesn’t make automated decisions or do profiling** within the meaning of Art. 22 GDPR. Evaluating your answers
and recommending what to practice serves teaching only and has no legal or similarly significant effect on you.

## 11. Children and teenagers

The app is intended for **everyone aged 13 and over**. Under the Czech act implementing GDPR (Act No. 110/2019 Coll.), a
child can consent to the processing of their own data **only from the age of 15**. For younger children, consent is given
by a parent or another legal guardian.

This concerns the microphone (section 3), anonymous statistics, and sending sentences the staff didn’t understand
(section 2). Leave statistics and sentence sending off until your guardian agrees; both can be turned off at any time in
**Settings → Privacy and data**.

## 12. Security

- **Firebase App Check** — verifies that requests come from the genuine app.
- **Firestore rules tied to the owner of the data** — nobody can reach someone else’s data. An access record can be read
  only by a signed-in account with the same verified email, and the list of access records can’t be listed from the app.
- **Encryption in transit (HTTPS) and at rest** — provided by Google.

## 13. Changes to this policy

We may update this policy. We’ll announce significant changes in the app or in the store description. The current
version is always available at:

<https://kulistakmarcel.github.io/italiano-privacy/en/>

## 14. Contact

Marcel Kulišťák, email: **italiano.vibe.app@gmail.com**
