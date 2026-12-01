# Changelog

Tutte le principali modifiche saranno documentate in questo file.

Il formato del file è basato su [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
e questo progetto aderisce a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.2.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/3.2.0) - 2026-12-01

### Changed

- Catalogo open data (`catalogAgid.rdf`) conforme a DCAT-AP_IT: copertura temporale, frequenza, parole chiave, dimensione e formato delle distribuzioni, titoli e descrizioni in inglese. Nuovo identificativo del dataset Monitoraggio semplificato (`monitoraggio-semplificato`)

### Fixed

- Open data Obiettivi di accessibilità: JSON e XML allineati al CSV (4° trimestre 2025)
- Open data Dichiarazione di accessibilità: CSV allineato a JSON e XML (anno 2024-2025)
- Open data Monitoraggio semplificato: intestazione del CSV inglese
- Open data Errori: nomi dei criteri di successo in inglese nei file JSON e XML inglesi
- Categoria "Scuole e Università" rinominata "Scuole" nel monitoraggio semplificato, nelle dichiarazioni e nel monitoraggio approfondito: comprende solo gli istituti scolastici (categoria IPA L33), le università sono conteggiate in "Altri Enti"
- Descrizioni dei dataset open data, refusi nelle note di rilascio, data della versione 2.3.0
- Dichiarazioni di accessibilità, confronto della conformità tra siti istituzionali e tematici: le due serie erano invertite

## [3.1.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/3.1.1) - 2026-11-25

### Fixed

- Deploy statico: `favicon.ico` tra i percorsi gestiti come non trovati

## [3.1.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/3.1.0) - 2026-11-25

### Added

- Deploy statico: configurazione dei percorsi non trovati (`not_found_paths`)

## [3.0.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/3.0.0) - 2026-11-24

### Changed

- Deploy statico su Devops-AWS (S3 e CloudFront): il sito è pubblicato come immagine `site` costruita con docker compose
- Configurazione per ambiente (host del modulo Feedback e modalità API) letta a runtime da `config.js`, non più fissata in fase di build: la stessa immagine va in collaudo e in produzione
- Accesso all'ambiente di collaudo limitato alla rete autorizzata o con credenziali

## [2.3.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.3.0) - 2026-01-14

### Changed

- Aggiornamento dati obiettivi di accessibilità 2025
- File open data

## [2.2.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.2.0) - 2025-12-19

### Changed

- Aggiornamento dati monitoraggio approfondito 2025

## [2.1.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.1.1) - 2025-12-17

### Fix

- Fix integrazione modulo Feedback

## [2.1.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.1.0) - 2025-12-15

### Added

- Integrazione modulo Feedback

## [2.0.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.0.1) - 2025-12-11

### Fix

- Stile accordion

### Added

- Test playwright

## [2.0.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/2.0.0) - 2025-12-05

### Changed

- Aggiornamento a Svelte 5
- [Issue #40](https://github.com/AgID/accessibilita-monitoraggio/issues/40)
- [Issue #44](https://github.com/AgID/accessibilita-monitoraggio/issues/44)
- [Issue #45](https://github.com/AgID/accessibilita-monitoraggio/issues/45)
- [Issue #46](https://github.com/AgID/accessibilita-monitoraggio/issues/46)
- Aggiornamento README

### Fix

- [Issue #39](https://github.com/AgID/accessibilita-monitoraggio/issues/39)

## [1.3.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.3.0) - 2025-11-06

### Changed

- Aggiornamento dati monitoraggio MAUVE Q2 2025, dichiarazioni 2025 e obiettivi Q3 2025

## [1.2.2](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.2.2) - 2025-10-10

### Update

- Aggiornamento link dichiarazione di accessibilità

## [1.1.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.1.1) - 2025-10-10

### Update

- Aggiornamento link dichiarazione di accessibilità

## [1.2.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.2.1) - 2025-06-13

### Fix

- [Issue #25](https://github.com/AgID/accessibilita-monitoraggio/issues/25)
- [Issue #29](https://github.com/AgID/accessibilita-monitoraggio/issues/29)
- [Issue #37](https://github.com/AgID/accessibilita-monitoraggio/issues/37)
- [Issue #38](https://github.com/AgID/accessibilita-monitoraggio/issues/38)
- [Issue #41](https://github.com/AgID/accessibilita-monitoraggio/issues/41)
- [Issue #43](https://github.com/AgID/accessibilita-monitoraggio/issues/43)

## [1.2.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.2.0) - 2025-05-05

### Added

- [Issue #1](https://github.com/AgID/accessibilita-monitoraggio/issues/1)
- [Issue #20](https://github.com/AgID/accessibilita-monitoraggio/issues/20)
- [Issue #21](https://github.com/AgID/accessibilita-monitoraggio/issues/21)
- [Issue #22](https://github.com/AgID/accessibilita-monitoraggio/issues/22)
- [Issue #23](https://github.com/AgID/accessibilita-monitoraggio/issues/23)
- [Issue #24](https://github.com/AgID/accessibilita-monitoraggio/issues/24)
- [Issue #25](https://github.com/AgID/accessibilita-monitoraggio/issues/25)
- [Issue #27](https://github.com/AgID/accessibilita-monitoraggio/issues/27)
- [Issue #28](https://github.com/AgID/accessibilita-monitoraggio/issues/28)
- [Issue #29](https://github.com/AgID/accessibilita-monitoraggio/issues/29)
- [Issue #30](https://github.com/AgID/accessibilita-monitoraggio/issues/30)
- [Issue #31](https://github.com/AgID/accessibilita-monitoraggio/issues/31)
- [Issue #33](https://github.com/AgID/accessibilita-monitoraggio/issues/33)
- [Issue #34](https://github.com/AgID/accessibilita-monitoraggio/issues/34)
- [Issue #37](https://github.com/AgID/accessibilita-monitoraggio/issues/37)
- Aggiornamento README

## [1.1.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.1.0) - 2025-04-04

### Changed

- Aggiornamento dati monitoraggio MAUVE Q1 2025 e obiettivi Q1 2025

## [1.0.2](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.0.2) - 2025-03-31

### Fix

- Download file opendata [Issue #32](https://github.com/AgID/accessibilita-monitoraggio/issues/32)

## [1.0.1](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.0.1) - 2025-01-22

### Fix

- Data in homepage, sezione dichiarazioni di accessibilità

## [1.0.0](https://github.com/AgID/accessibilita-dashboard/releases/tag/1.0.0) - 2025-01-20

### Added

- [Issue #4](https://github.com/AgID/accessibilita-monitoraggio/issues/4)
- [Issue #5](https://github.com/AgID/accessibilita-monitoraggio/issues/5)
- [Issue #6](https://github.com/AgID/accessibilita-monitoraggio/issues/6)
- [Issue #10](https://github.com/AgID/accessibilita-monitoraggio/issues/10)
- [Issue #11](https://github.com/AgID/accessibilita-monitoraggio/issues/11)
- [Issue #12](https://github.com/AgID/accessibilita-monitoraggio/issues/12)
- [Issue #15](https://github.com/AgID/accessibilita-monitoraggio/issues/15)
- [Issue #16](https://github.com/AgID/accessibilita-monitoraggio/issues/16)
- [Issue #17](https://github.com/AgID/accessibilita-monitoraggio/issues/17)
- [Issue #18](https://github.com/AgID/accessibilita-monitoraggio/issues/18)
- [Issue #19](https://github.com/AgID/accessibilita-monitoraggio/issues/19)
