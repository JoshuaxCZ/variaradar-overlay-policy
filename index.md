# Bike Radar Overlay – zásady ochrany soukromí

*Poslední aktualizace: 7. září 2026*

[English version](#bike-radar-overlay--privacy-policy)

Bike Radar Overlay zpracovává data z cyklistického radaru, Bluetooth, polohu,
rychlost, navigační pokyny, nastavení a historii jízd místně v zařízení
uživatele, aby mohl poskytovat požadované funkce.

Aplikace neobsahuje reklamy, analytické služby, Firebase Crashlytics ani jinou
službu automatické telemetrie. Tato data automaticky neodesílá vývojáři ani
jiným příjemcům.

Produkční verze 0.9.50 neobsahuje Google Play Billing a nenabízí nákupy v
aplikaci. Případná budoucí aktivace plateb bude vyžadovat aktualizaci těchto
zásad a příslušných údajů v Google Play.

## Oprávnění a místní data

- Bluetooth slouží k vyhledání podporovaného cyklistického radaru a komunikaci s ním.
- Poloha slouží k výpočtu aktuální rychlosti a ujeté vzdálenosti. Souřadnice nejsou součástí reportů podpory.
- Přístup k oznámením, pokud jej uživatel povolí, slouží místně k zobrazení podporovaných navigačních pokynů.
- Oprávnění pro overlay, foreground service, oznámení, wake lock a vibrace zajišťují radarový overlay a funkci Smart Screen.
- Nastavení, historie jízd a diagnostické logy zůstávají v úložišti aplikace.
- Pravidla zálohování aplikace vylučují tato data z cloudové zálohy Androidu a přenosu mezi zařízeními.

## Volitelné reporty podpory

Uživatel může zvolit funkci **Nahlásit problém**. Po zobrazení informací o obsahu
reportu a výslovném potvrzení aplikace otevře e-mailového klienta uživatele s
konceptem zprávy adresované na [support-bro@vgos.cz](mailto:support-bro@vgos.cz).
Aplikace sama zprávu neodesílá.

Běžný report obsahuje pouze verzi aplikace, úroveň API Androidu, čas vytvoření a
prázdné místo, kam může uživatel popsat problém. Po neočekávaném pádu může
obsahovat také názvy tříd výjimek a zásobník volání.

Vygenerovaný report neobsahuje zprávy výjimek, aplikační logy, polohu, historii
jízd, Bluetooth identifikátory, názvy zařízení, nastavení ani uživatelské
soubory. Uživatel může koncept před odesláním zkontrolovat, upravit nebo zahodit.
E-mailová aplikace může podle vlastních zásad doplnit adresu odesílatele, podpis
nebo jiné údaje.

Neodeslaný report pádu zůstává pouze v nezálohovaném úložišti aplikace, dokud jej
uživatel neotevře pro odeslání, nezahodí, nevymaže data aplikace nebo aplikaci
neodinstaluje.

## Sdílení a uchovávání

Bike Radar Overlay nesdílí žádná data automaticky. Pokud uživatel e-mailový
report odešle, vývojář obdrží konečný, uživatelem schválený obsah za účelem
podpory a odstranění závady. Report bude uchován pouze po dobu potřebnou k
tomuto účelu.

## Kontakt

Dotazy k ochraně soukromí nebo podpoře:
[support-bro@vgos.cz](mailto:support-bro@vgos.cz).

---

# Bike Radar Overlay – Privacy Policy

*Last updated: September 7, 2026*

[Česká verze](#bike-radar-overlay--zásady-ochrany-soukromí)

Bike Radar Overlay processes cycling-radar, Bluetooth, location, speed,
navigation, settings and ride-history data locally on the user's device to
provide the requested features.

The app does not contain advertising, analytics, Firebase Crashlytics or
another automatic telemetry service. It does not automatically transmit this
data to the developer or another recipient.

The production build of release 0.9.50 does not include Google Play Billing and
does not offer in-app purchases. Any future activation of payments will require
an update to this policy and the relevant Google Play disclosures.

## Permissions and local data

- Bluetooth is used to find and communicate with a supported cycling radar.
- Location is used to calculate current speed and distance. Location coordinates are not included in support reports.
- Notification access, when enabled by the user, is used locally to display supported navigation instructions.
- Overlay, foreground-service, notification, wake-lock and vibration permissions support the visible radar and Smart Screen features.
- Settings, ride history and diagnostic logs remain in app-specific storage.
- Backup rules exclude these records from Android cloud backup and device transfer.

## Optional support reports

The user may choose **Report a problem**. After a clear disclosure and explicit
confirmation, the app opens the user's email client with a draft addressed to
[support-bro@vgos.cz](mailto:support-bro@vgos.cz). The app itself never sends
the message.

A normal report contains only the app version, Android API level, generation
time and an empty area where the user may describe the issue. Following an
unexpected crash, it may also contain exception class names and stack frames.

The generated report does not include exception messages, application logs,
location, ride history, Bluetooth identifiers, device names, settings or user
files. The user can inspect, edit or discard the draft before sending. Their
email application may add their sender address, signature or other information
under that application's own privacy terms.

A pending crash report remains only in non-backed-up app storage until the user
opens it for email, discards it, clears app data or uninstalls the app.

## Sharing and retention

Bike Radar Overlay does not share data automatically. If the user sends an email
report, the developer receives its final user-approved contents for support and
defect resolution. The report is retained only as long as needed for that
purpose.

## Contact

Privacy or support questions:
[support-bro@vgos.cz](mailto:support-bro@vgos.cz).
