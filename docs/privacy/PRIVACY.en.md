# AP Reelume privacy policy

[Versión en español](PRIVACY.es.md)

Effective from 27 December 2026.

**In short**

- AP Reelume does not send your videos to anyone, and it does not send its publisher your list of videos or what you watch.
- It needs no account, shows no advertising, and has no telemetry of its own. It connects to the internet only if you turn
  on or ask for something that needs it.
- If you turn on title identification, the titles of your videos, taken from the file names, are sent to TMDB, a service in
  the United States. It is off to begin with.
- If you install it from Microsoft Store, Microsoft gives the publisher statistics, crash reports, and the reviews you post.

This policy covers the official versions of AP Reelume: those in Microsoft Store and those in the [publisher's GitHub
repository](https://github.com/apvisualsolutions/ap-reelume). It does not cover copies modified or distributed by
others, or the third-party services mentioned here. It explains how data is handled; it does not change the licence or the
rights the law gives you.

## Who publishes AP Reelume and how to get in touch

AP Reelume is published by Carlos Armando Puche Martín, trading as AP Smart Code Solutions (Spain). That is a trading name,
not a company. Below, "the publisher" means that person, who is also the Owner named in the licence.

Privacy contact: smartcode@apsolutions.company

The publisher is the controller of the personal data the publisher receives: the messages you send and the data Microsoft
Store provides. The application does not send the publisher the data it keeps on your computer.

## What is kept on your computer

The application keeps its data in a folder on your computer. In the Microsoft Store edition it is the `AP Reelume` folder
inside your user folder (`%USERPROFILE%\AP Reelume`); in the one downloaded from GitHub, `%LOCALAPPDATA%\APSolutions\LocalMedia`. Another one can be chosen with the Windows environment
variable `AP_LOCALMEDIA_DATA_ROOT`. It holds:

- your library's catalogue, with the folders and names of your files;
- what you have watched and where you left off, your favorites, and your ratings;
- your settings and the permissions you have given;
- the images you choose, those downloaded from TMDB, and stills the application takes from your own videos;
- the TMDB data for your titles, and the backups;
- if you use them, the diagnostics report and downloaded updates.

Outside that folder, the application may leave temporary sound fragments in `%TEMP%\ApSolutions.LocalMedia`, which it
deletes when it finishes or, if it closed unexpectedly, the next time it opens, and, if you turn it on, starting with Windows.
The playback engine may also keep copies of the cover art embedded in your videos in `%APPDATA%\vlc\art`, a folder the VLC
player also uses. In the Microsoft Store edition, Windows may keep that cover art in the private folder it reserves for the
application, which is deleted when you uninstall it.

The application gives the publisher no access to that data. It leaves your computer only in the cases this policy explains,
or if you take it elsewhere yourself: for example, by exporting a backup or using a synchronised folder.

**How it is protected.** Windows permissions protect it and, if you have turned it on, so does your disk encryption; the
application adds no encryption of its own. The application's connections to TMDB and GitHub are encrypted (HTTPS).

**Backups.** They include the paths of your folders and your history, so keep them somewhere safe. Of those you make with
"Create a backup now", the application keeps the five latest. It also makes an automatic backup before updating its database
or restoring another one: each time it opens correctly, it keeps at most the three latest of each kind and deletes any that
are 180 days old. While your library has no folder added, it deletes none.

**How to delete it.** Uninstalling the application does not delete it. To remove it, turn off starting with Windows if you
had turned it on, close the application, and delete that folder. First check that you keep nothing else in it and take out
any backups you want to keep: this cannot be undone. To remove everything, also delete whatever remains in
`%APPDATA%\vlc\art`; if you use VLC, its cover art is there too. Backups saved elsewhere are deleted separately.

## What can leave your computer

The application connects to the internet only for the following. In a new installation, none of it happens until you
turn it on or ask for it. Your choice is kept if you reinstall the application, and restoring a backup brings back the
settings that backup had. The exact addresses are at the end.

### Identifying titles with TMDB

TMDB (The Movie Database) is an online database of films and shows. To use it you need an account with them and a token,
which is a personal key that TMDB gives you. If you supply your token and turn on "Identify titles with TMDB", the
application asks TMDB directly for the details and images of your titles. It does so when it scans your folders, including
automatic scans, and when you ask to identify, search for, or refresh a title, or to see its other posters. If you also turn
on "Refresh the oldest entries on their own", it does so when the application opens too. TMDB receives:

- the title worked out from the file name, or the text you type when searching;
- the year, if known, the language, and the title's identifier;
- your token, which lets it link the requests to your account;
- your IP address, the number that identifies your internet connection.

**The title can be the whole file name, without its extension.** If a video is called "Ana's wedding.mp4", "Ana's wedding"
may be sent. If any video's name contains details about you or other people that you do not want to send, do not turn this
on.

**Your videos, the paths of your folders, and your history are never sent.**

You supply the token in the Windows environment variable `AP_LOCALMEDIA_TMDB_TOKEN`. The application reads it from there and
does not keep it in its data or its backups; to remove it, delete that variable.

**Your consent.** TMDB is only asked with your consent, which you give by turning the feature on. You can withdraw it
whenever you like in **Settings › Privacy and diagnostics**: no further requests are made, apart from any already under way,
and this does not affect those already made. If the application tells you that it could not save the change, make it again
the next time you open it.

**What TMDB does with that data.** It handles the data independently, under its [privacy
policy](https://www.themoviedb.org/privacy-policy), which also lets it use the data for purposes of its own. It receives the
data in the United States, and the publisher cannot assure you that this is covered by a European Commission adequacy
decision or by other GDPR safeguards: your data and your rights may be less protected there than in the European Union. By
turning the feature on, you accept that the data is sent on those terms.

**How long it is kept on your computer.** The application deletes TMDB data and images once they are more than 180 days old.
It does this when it opens or, if it is busy, as soon as it is not. It keeps titles, the year, TMDB identifiers, and the
details you have written, changed or locked yourself. A backup keeps what was there when it was made.

### Checking for updates

- **Microsoft Store edition:** updates come through Microsoft Store. The application does not look for them.
- **Edition downloaded from GitHub:** if you press "Check now" or turn on the automatic check, the application asks GitHub,
  and it downloads the new version only if you confirm. This is only done with your permission, and you can turn the
  automatic check off whenever you like in **Settings › Updates**. GitHub (GitHub, Inc., in the United States, or GitHub
  B.V., in the Netherlands) receives your IP address and the application's name and version, and handles them under its
  [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Links that open in your browser

Some buttons open a YouTube, GitHub, or Microsoft page in your browser, only when you press them. Each one's own privacy
policy applies there.

## If you install it from Microsoft Store

Microsoft handles your data independently, under its [privacy
statement](https://www.microsoft.com/en-us/privacy/privacystatement). It gives the publisher:

- installation and usage statistics (for example, by country, age group, and gender);
- the reviews you post, with your visible name, your country, and the version you use;
- technical crash reports, with the date, the application and Windows versions, the computer's model, and details of the
  error. On test versions of Windows (Insider), a report may include part of the application's memory and, in it, a title or
  a path.

The publisher uses that data to fix and improve the application and to reply to reviews, on the basis of a legitimate
interest in the application working well and in looking after the people who use it. The publisher does not use the
statistics or crash reports to identify you. The publisher consults them in Microsoft's tool, and Microsoft decides how long
they are shown. If the publisher keeps a copy, any personal data in it is deleted within 30 days. What Windows sends to
Microsoft is controlled in Windows privacy settings.

## Diagnostics reports

They are off in a new installation. If you turn them on, you can ask for a report, read it on screen, and save it on
your computer. The application does not send it to anyone. If you turn them off, it deletes the report it had saved.

## If you write to the publisher

If you send an email, the publisher uses your address and what you say to answer you, deal with your request and, if you
report a fault or suggest something, fix or improve the application. The basis is a legitimate interest in looking after
people who write and in maintaining the application or, if you exercise a right, compliance with a legal obligation. You do
not have to give any data, but without an address the publisher cannot reply.

The publisher deletes the message no later than one year after the last reply. After that it may only be kept blocked,
without being used, for three years at most, in case a claim has to be answered; it is then erased.

The messages are hosted, on the publisher's behalf, by its email provider, which keeps the mailboxes and their backups in the
European Union (currently in France and Germany). The companies that provider uses to deliver the service might process data
outside the European Economic Area; in that case the European Commission's standard contractual clauses apply, and you can ask
for a copy at the contact address. A deleted message may take a little longer to disappear from the provider's backups.

If you write on GitHub, your message may be public. The publisher uses it for the same purposes and on the same basis as an
email, and it stays there until it is deleted: you can ask the publisher to remove it. GitHub also handles it under its own
rules.

Do not send passwords, tokens, or personal files. The publisher will not ask you for them by email.

## Your rights

The European Union's General Data Protection Regulation (GDPR) and Spanish Organic Law 3/2018 apply. The publisher makes no
automated decisions about you and builds no profiles.

You can ask the publisher for a copy of the personal data about you that the publisher handles (access), to correct it
(rectification), to delete it (erasure), to stop using it while a question is settled (restriction) and, where the law
provides for it, to give it to you to take elsewhere (portability). Writing to the contact address is enough, and it is free
of charge. You control the data the application keeps on your computer.

**Right to object.** You can object at any time, on grounds relating to your situation, to the publisher handling your data
on the basis of a legitimate interest: the data in your messages and the data Microsoft provides.

You can complain at any time to the [Spanish Data Protection Agency](https://www.aepd.es) or to the data protection
authority of your country.

## Minors

The application is not specifically aimed at minors and does not ask anyone to register. If you are under 14 (16 in some
countries), only your parent or guardian may turn on identification with TMDB. TMDB also has its own age limits.

## Changes to this policy

If what the application does with data changes, this text and its date will be updated before the version that includes
the change is distributed. If the change needs your consent, the application will ask you for it.

## Technical detail: addresses the application uses

| Destination | When | What for |
|---|---|---|
| `api.themoviedb.org` | Only with "Identify titles with TMDB" turned on and a token | Get a title's details |
| `image.tmdb.org` | Only with "Identify titles with TMDB" turned on | Download its images |
| `api.github.com` | Only in the GitHub edition, when checking for a new version | Ask about the version |
| `github.com` | Only in the GitHub edition, when downloading a version you have confirmed | Download the package |
| `objects.githubusercontent.com` | Only during that same download | GitHub storage |
| `*.githubusercontent.com` | Only during that same download | GitHub storage |
| `www.youtube.com` | Your browser opens it, when you press "Watch trailer" | Watch the trailer |
| `github.com` | Your browser opens it, when you press "Read the privacy policy" | Read this policy |
| `apps.microsoft.com` | Your browser opens it, when you press the Microsoft HEVC Video Extensions button | Install the decoder |
| `support.microsoft.com` | Your browser opens it, when you press the Media Feature Pack button | Read how to install it |
