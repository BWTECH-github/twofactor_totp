# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [1.0.8] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [1.0.7] - 2026-11-24

### Behoben
- Anmeldung: Nach einem falschen Code gilt das Codefeld als ungültig.
- Einrichtung: Statt „Nicht bestätigt“ sagt die Meldung, dass der Code falsch oder abgelaufen ist und der aktuelle Code aus der App einzugeben ist.

## [1.0.6] - 2026-11-24

### Behoben
- Ein falscher Code wird mit dem Eingabefeld angesagt (bei der Anmeldung und bei der Einrichtung); bei der Einrichtung gilt das Feld bis zur nächsten Eingabe als ungültig.

## [1.0.5] - 2026-11-23

### Behoben
- Verwaltung: Die Seite springt beim Laden der Kontenliste nicht mehr.

## [1.0.4] - 2026-11-04

### Geändert
- Setzt owncloud.online 11.1 voraus.

## [1.0.3] - 2026-10-29

### Behoben

- Persönliche Einstellungen: Beschriftung über dem Codefeld, Enter
  bestätigt den Code, nach der Bestätigung schließt sich die Einrichtung
  und die Karte meldet den Erfolg; der Fokus springt beim Einschalten in
  das Codefeld.
- Anmeldung: sichtbare Beschriftung des Codefelds; „Anmelden abbrechen“
  ist auf der weißen Karte lesbar und groß genug zum Antippen.

## [1.0.2] - 2026-10-08

### Behoben

- TOTP einrichten: „Authentifizierungscode“ steht als sichtbare Beschriftung
  über dem Feld statt als Platzhalter darin. Der Platzhalter war breiter als
  das 130-px-Feld und verschwand beim Tippen.

## [1.0.1] - 2026-10-07

### Fixed

- Anrede (de_DE): „Zur Aktivierung des zweiten Faktors, bestätige den Authentifizierungscode unten.“ stand im Sie-Katalog in Du-Form; jetzt „Bestätigen Sie zur Aktivierung des zweiten Faktors den Authentifizierungscode unten.“
- Anrede (de_AT): Derselbe Satz stand im sonst siezenden Katalog de_AT in Du-Form – im Einrichtungsdialog standen „Scannen Sie …“ und „bestätige …“ untereinander. Jetzt auch dort „Bestätigen Sie …“.
- Sprache: Der Alternativtext des QR-Codes („QR code for TOTP authenticator setup“, Einrichtung in den persönlichen Einstellungen und bei der erzwungenen Einrichtung nach der Anmeldung) fehlte in allen deutschen Katalogen; Sprachausgabe und Ersatztext waren englisch.
- Anrede: de_CH mischte Du und Sie; „Scanne den QR-Code unten …“ duzt jetzt wie die übrigen Texte. de_AT bleibt durchgehend beim Sie seiner Community-Übersetzung.

## [1.0.0] - 2026-10-01

Erste Version der Redesign-Linie (owncloud.online 11.1); 0.10.x bleibt die
Linie für den bisherigen Kern.

### Changed

- Verwaltungsseite "TOTP zurücksetzen" neu gestaltet: deutsch übersetzt, Konten
  als Tabelle mit Kästchen (Anzeigename, Konto, E-Mail, Status) statt eines
  Mehrfachauswahlfelds mit allen Konten, standardmäßig nur Konten mit TOTP,
  beschriftete entprellte Suche, seitenweises Laden (25 je Seite), Zähler
  "n ausgewählt", Lade-, Leer- und Fehlerzustand, Meldungen über eine
  Live-Region. "Ausgewählte zurücksetzen" fragt mit den Kontonamen nach, "Alle
  zurücksetzen" steht abgesetzt in einem Gefahrenbereich und verlangt das
  Bestätigungswort.
- Der Status unterscheidet jetzt "TOTP eingerichtet" (bestätigter Schlüssel)
  von "Einrichtung nicht abgeschlossen" (Schlüssel ohne Bestätigung, wie ihn
  die Anmeldung bei verpflichtender Zwei-Faktor-Anmeldung anlegt).
- `GET /admin/users` blättert (`limit` höchstens 100, `offset`, `onlyTotp`)
  und liefert `hasMore`, `nextOffset`, `total`, `totpCount` sowie je Konto
  `totpVerified`. Die Suche lädt nicht mehr alle Schlüssel samt Geheimnis,
  sondern nur Kennung und Bestätigung. Endpunkte, Administratorpflicht und
  CSRF-Schutz sind unverändert.

## [0.10.4] - 2026-09-26

### Fixed

- Umzug alter Datenbanken: Konten, die TOTP unter 0.4.3 oder älter (ownCloud
  9.1/10.0) eingerichtet hatten, verloren beim Update ihren zweiten Faktor
  stillschweigend. Die Spalte `verified` kam mit 0.4.4 und steht für alle
  vorhandenen Zeilen auf false; seitdem gilt nur ein bestätigter Schlüssel. Der
  neue Reparaturschritt `VerifyLegacySecrets` (post-migration) markiert diese
  Schlüssel als bestätigt, solange `installed_version` noch vor 0.4.4 liegt, und
  stellt damit das Verhalten von 0.4.3 wieder her. Unbestätigte Schlüssel aus
  0.4.4 und neuer bleiben unbestätigt, ein zweiter Lauf tut nichts. Die Anzahl
  steht samt Befehl zum Zurücknehmen im Serverprotokoll.

## [0.10.3] - 2026-08-13

### Fixed

- Paketbau nahm css nicht mit; die Verwaltungsseite laedt ein Stylesheet,
  das im Paket nicht enthalten war.

## [0.10.2] - 2026-08-13

### Changed

- Produktname, Beschreibung und uebersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [Unreleased] - xxxx-xx-xx

## [0.10.1] - 2026-07-31

### Fixed
- No longer bundles `paragonie/constant_time_encoding`, which the server already
  provides (at a newer major, v3). Because a bundled `vendor/autoload.php` is
  prepended ahead of the server's autoloader, shipping the older v2 copy could
  shadow the server's v3 and break Base32 handling on a future server bump. The
  package is now declared via `composer replace`, so the app always uses the
  server's copy. Verified: TOTP secret generation and code verification
  (`christian-riesen/otp`) work unchanged against the server's constant_time v3.

## [0.9.0] - 2024-01-09

- [#311](https://github.com/owncloud/twofactor_totp/pull/311) - feat: allow occ admin to delete user's secrets


## [0.8.1] - 2023-11-02

- [#305](https://github.com/owncloud/twofactor_totp/pull/305) - Fix problem with enforced 2fa and encryption 


## [0.8.0] - 2023-07-27

### Changed

- [#292](https://github.com/owncloud/twofactor_totp/pull/292) - Show qr on challenge page if not configured for the user
- Minimum core version 10.11, minimum php version 7.4

## [0.7.5] - 2023-05-25

### Fixed

- Always return an int from Symfony Command execute method - [#288](https://github.com/owncloud/twofactor_totp/pull/288)
- [QA] missing dependency on php-imagick - [#261](https://github.com/owncloud/twofactor_totp/issues/261)
- Dependencies updated

## [0.7.4] - 2022-01-14

### Changed

- Align the code input field with the submit button on login [#249](https://github.com/owncloud/twofactor_totp/issues/249)

## [0.7.3] - 2021-11-09

- Adapt to new login design - [#39053](https://github.com/owncloud/twofactor_totp/issues/237)
- Dependencies updated

## [0.7.2] - 2021-05-26

### Fixed

- Translate "Verify" Button - [#215](https://github.com/owncloud/twofactor_totp/issues/215)
- Translate DisplayName - [#216](https://github.com/owncloud/twofactor_totp/issues/216)

### Changed

- Bump libraries


## [0.7.1] - 2021-01-07

### Fixed

- Fix file integrity check - [#198](https://github.com/owncloud/twofactor_totp/issues/198)

### Changed

- Bump libraries

## [0.7.0] - 2020-06-19

### Fixed

- Fix casting problem - [#182](https://github.com/owncloud/twofactor_totp/issues/182)

### Changed

- Support PHP 7.4 - [#175](https://github.com/owncloud/twofactor_totp/issues/175)
- Bump libraries

## [0.6.1] - 2019-10-17

### Added

- occ command for deleting redundant secrets - [#133](https://github.com/owncloud/twofactor_totp/pull/133)
- Php 7.3 support - [#136](https://github.com/owncloud/twofactor_totp/pull/136)

## [0.6.0] - 2019-07-11

### Added

- add validate api for totp [#38](https://github.com/owncloud/twofactor_totp/pull/38)

## [0.5.3] - 2019-03-14

### Fixed

- Disable TOTP after user deletion - [#89](https://github.com/owncloud/twofactor_totp/issues/89)

## [0.5.2] - 2018-12-03

### Changed

- Set max version to 10 because core platform is switching to Semver
- Updating QR code library - [#39](https://github.com/owncloud/twofactor_totp/issues/39)

## [0.5.1] - 2018-09-28

### Fixed

- do not allow multiple uses of the same key [#63](https://github.com/owncloud/twofactor_totp/pull/63) [#66](https://github.com/owncloud/twofactor_totp/pull/66)

## [0.5.0] - 2018-09-28

### Added

- add commands to change verified state of secret [#53](https://github.com/owncloud/twofactor_totp/pull/53)
- hu_HU translation improved [d3bbe03](https://github.com/owncloud/twofactor_totp/commit/d3bbe03976fae9467ce6197a4d2dff6f05589bf3)
- is translation improved [1ec5bae](https://github.com/owncloud/twofactor_totp/commit/1ec5baee7007933cc91d73edac58a6f51e0721b4)
- cs_CZ translation improved [4ee81d4](https://github.com/owncloud/twofactor_totp/commit/4ee81d4d8d6cd8d68b1eacf8572c02f9122d5415), [0b01b50](https://github.com/owncloud/twofactor_totp/commit/0b01b505e8373941ee6066082bb3a35101af405a),
[ec10461](https://github.com/owncloud/twofactor_totp/commit/ec104613388c3436b1dce4733bbf92f6495527c9)
- pl translation improved [b5d787c](https://github.com/owncloud/twofactor_totp/commit/b5d787c760b508a780564d654ed5bf8bb6d9e464)
- fi_FI translation improved [d8d18b](https://github.com/owncloud/twofactor_totp/commit/d8d18bcab511e12dc380498b74e250ffdf91f370)

## [0.4.4] - 2018-02-15

### Added

- Support for php7.2 [#32](https://github.com/owncloud/twofactor_totp/pull/32)

### Changed

- Enabling the second factor requires a mandatory authentication [#28](https://github.com/owncloud/twofactor_totp/pull/28)
- Adjusted application display name [#43](https://github.com/owncloud/twofactor_totp/pull/43)

## 0.4.0 – 2016-08-19

- Cloud ID, product name and URL encoded in QR code label
- Support for NC11/OC9.1

## 0.3.0 – 2016-06-09

### Added

- App is now signed

[Unreleased]: https://github.com/owncloud/twofactor_totp/compare/v0.9.0...master
[0.9.0]: https://github.com/owncloud/twofactor_totp/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/owncloud/twofactor_totp/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/owncloud/twofactor_totp/compare/v0.7.5...v0.8.0
[0.7.5]: https://github.com/owncloud/twofactor_totp/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/owncloud/twofactor_totp/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/owncloud/twofactor_totp/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/owncloud/twofactor_totp/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/owncloud/twofactor_totp/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/owncloud/twofactor_totp/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/owncloud/twofactor_totp/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/owncloud/twofactor_totp/compare/0.5.3...v0.6.0
[0.5.3]: https://github.com/owncloud/twofactor_totp/compare/0.5.2...v0.5.3
[0.5.2]: https://github.com/owncloud/twofactor_totp/compare/0.5.1...0.5.2
[0.5.1]: https://github.com/owncloud/twofactor_totp/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/owncloud/twofactor_totp/compare/0.4.4...0.5.0
[0.4.4]: https://github.com/owncloud/twofactor_totp/compare/0.3...0.4
