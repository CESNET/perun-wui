Upgrade notes

## [6.5.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.4.1...v6.5.0) (2026-11-30)


### Features

* do not send `token` param in bug reports ([329f279](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/329f2798f9fcb1dd55ccb81b59b7d89af780742c))


### Bug Fixes

* **consolidator:** confirmation dialog when consolidating via token ([82fa987](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/82fa987645e74a2e62b37c7d3a8c4784e9f735d5))

## [6.4.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.4.0...v6.4.1) (2026-11-26)


### Bug Fixes

* **consolidator:** confirmation dialog when consolidating via token ([f5d94d6](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/f5d94d6d5fb48d193213eced82e1bb8db795afa6))

## [6.4.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.3.2...v6.4.0) (2026-11-19)


### Features

* **registrar:** adapt WUI to changes to the backend API ([d1b9a48](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/d1b9a4878efc8937eec7d92104aa779b604da3b7))

## [6.3.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.3.1...v6.3.2) (2026-10-05)


### Bug Fixes

* **registrar:** do not hide cesid proxy from options ([c101fe8](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/c101fe8448336a0f455a438049f754b12d0eca85))

## [6.3.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.3.0...v6.3.1) (2026-09-22)


### Reverts

* chore: migrate to newer gwt plugin ([243c8fc](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/243c8fc5f143d9b7ab3994593ea185b49ffe83a0))

## [6.3.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.2.1...v6.3.0) (2026-09-21)


### ⚠ BREAKING CHANGES

* need to update documentation/configuration

### Features

* added basic branding for CESID ([d2304b0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/d2304b0de4fb1508963af084adb98b2df3625b4f))
* **consolidator:** added template for LS CAS proxy ([0af2270](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/0af2270d6d5e62fc9823474603a3cc854e034945))
* **registrar:** add hyphens check to einfra login ([1725d3a](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/1725d3a22fa9d9b49efeeafc285b2b2da20f2dd9))


### Bug Fixes

* matomo analytics uses specific port in MU template ([182b7a6](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/182b7a662ffae775298486945bc1455864338f23))
* **registrar:** enforce using CESID proxy when on CESID branding ([bf60361](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/bf60361eda2e97a34b9ad0c671130374b87189d6))
* remove reference to EGI from LS footer ([4dc1a3e](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/4dc1a3e8596a4122906729903c75c465e741554e))


### Others

* remove support for samba password ([5d8c402](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/5d8c402d9e9bc6bce13b8bf6c8e49f60351412d4))

## [6.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.2.0...v6.2.1) (2026-07-14)


### Bug Fixes

* remove newline formatting when sending rt message ([053ece7](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/053ece7e9ad6bbe124d4c09934b3f577e70d7dbc))

## [6.2.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.1.0...v6.2.0) (2026-06-24)


### Features

* **registrar:** also check whether user is applied to VO in new Registrar ([f9ef8e7](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/f9ef8e7bc914fa2ce7d1dfb195aa8987de2a2e81))


### Bug Fixes

* **deps:** update gwtversion to v2.13.1 ([0d2e5f7](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/0d2e5f7eb48a93b2a85a3c30d2940d7abc8b4911))

## [6.1.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v6.0.0...v6.1.0) (2026-06-02)


### Features

* **registrar:** redirect to new registrar ([6ed9f4e](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6ed9f4ed36751ee9804536bd1adc76636800c115))

## [6.0.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.3.2...v6.0.0) (2026-03-05)


### ⚠ BREAKING CHANGES

* Older browsers like IE10 are no longer supported.

### Features

* update project to gwt 2.10.0 and java 11 ([fde78ce](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/fde78cefb20a23a4f5e6cfc34a359d2b31a1ca36))
* update project to gwt 2.13.0 ([9a9204c](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/9a9204cbec40b8debde28627da5abec2a8cc4e8f))


### Bug Fixes

* changed hardcoded site id for analytics on mu instance ([9e3968c](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/9e3968c3d48dcfa2a4d4260ce542d12c7a199870))

## [5.3.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.3.1...v5.3.2) (2026-02-03)


### Bug Fixes

* remove locale from external query params ([34876d7](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/34876d778f3ac7b52acac85e18448e94119239a3))

## [5.3.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.3.0...v5.3.1) (2026-01-28)


### Bug Fixes

* updated year in all templates, license and readme ([a10fde4](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/a10fde4db11ab526bb70ac85b35da710c3f43354))

## [5.3.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.2.1...v5.3.0) (2025-12-14)


### Features

* **registrar:** add message for non-eligible e-INFRA CZ applicants ([70f832f](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/70f832f8f8dd34df49c4f0efb0d5d0e0b9e4765b))

## [5.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.2.0...v5.2.1) (2025-12-05)


### Bug Fixes

* **pwdreset:** fixed translation of vsup password help ([6f57e28](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6f57e28735e0f2bedbced0986a24708a7a2b1fbd))

## [5.2.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.1.0...v5.2.0) (2025-11-28)


### Features

* **registrar:** raise minimum password length to 12 characters ([5db8cac](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/5db8cacdd738be9a66db1e966007cfb15c5a4c4c))

## [5.1.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v5.0.0...v5.1.0) (2025-11-21)


### ⚠ BREAKING CHANGES

* **registrar:** previously broken `checkSimilarUsersAgain` functionality will now be triggered, check `findSimilarUsers` config

### Features

* password validation now always checks whether parts of login are present ([1fe0bc5](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/1fe0bc571853fd9bb3225175528961899f8bf7ea))


### Bug Fixes

* **registrar:** set PREFILLED form state ([a7742dc](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/a7742dc315cbf52f3660aa91790eaa499c70d19c))

## [5.0.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.12.3...v5.0.0) (2025-08-01)


### ⚠ BREAKING CHANGES

* ServicesPackage and all related functionality removed

### Features

* **registrar:** support ceitec-specific registrations ([53cca5c](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/53cca5cbc7f5f8cfa229cda9c0b5ac40083c51c2))
* **registrar:** support passing custom url params to registrar initialization ([52d3fdc](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/52d3fdc363a80d43ea75ec1c2ac4af9db9742635))


### Others

* remove ServicesPackage ([b49145d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/b49145d1732953210df396588d0a448724ed6f98))

## [4.12.3](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.12.2...v4.12.3) (2025-07-08)


### Bug Fixes

* **consolidator:** migrate elixir to lslogin ([6ec10f4](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6ec10f4118e9f01ee1d117e84d5f6398ba7e60de))

## [4.12.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.12.1...v4.12.2) (2025-06-23)


### Bug Fixes

* empty prefilled required form field adjustment ([2dc4c25](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/2dc4c2523f314464d6a317bd57b11c0b45198b9d))
* updated footer template for cesnet and einfra ([25c0dce](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/25c0dce971781dfbfb05521b0e58f4aff7a8133e))

## [4.12.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.12.0...v4.12.1) (2025-05-14)


### Bug Fixes

* grammar and stylistic fixes in registrar ([7d61ab3](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/7d61ab380ef0906c478b9c57ea9a4fdf1074c132))

## [4.12.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.11.1...v4.12.0) (2025-05-07)


### ⚠ BREAKING CHANGES

* Set `wayf.authnContextClassRef` to "urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified%20
urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport%20urn:cesnet:proxyidp:template:cesnet".

### Features

* make authn context class refs configurable ([15d12e2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/15d12e239c1854a7e35d692fb5f0c02afda85290))

## [4.11.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.11.0...v4.11.1) (2025-03-24)


### Bug Fixes

* **consolidator:** reflect entityid change on migration of checkin to keycloak ([f677855](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/f6778559a12b4e93d79aac1883a8889fa8e67f9d))
* **consolidator:** removed option to join personal certificates ([f8ca619](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/f8ca6194dd40bea1ae547cb473c24809b47eb94b))

## [4.11.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.10.0...v4.11.0) (2025-03-10)


### Features

* **profile:** prevent preferred email change if disabled in config ([8bd3d24](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/8bd3d24a5c548ed8b85d5f621f29f6b1441a947c))

## [4.10.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.9.2...v4.10.0) (2025-01-09)


### ⚠ BREAKING CHANGES

* removed security teams

### Features

* new regex for email address validation ([d2e0295](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/d2e0295fe6a3e4ab459855af7b1ab76b74a7480c))


### Bug Fixes

* updated year in webapp templates, readme and license ([0b5e238](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/0b5e238ebe46cc0b66e72945de1856b3e4a2e28c))


### Others

* remove security teams ([6ccf7df](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6ccf7df92c9977d4542348e556c13967dbe51433))

## [4.9.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.9.1...v4.9.2) (2024-11-21)


### Bug Fixes

* **registrar:** allow for uppercase in top level domain of email ([70ac796](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/70ac7965a4769d7fa2897775ad5f20a363e5f60a))
* **registrar:** improved messages on faulty disabled items ([0c9f0b5](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/0c9f0b556bc201b20af79eda3bd7d5b0113b5e8f))

## [4.9.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.9.0...v4.9.1) (2024-11-12)


### Bug Fixes

* **registrar:** allow for uppercase in top level domain of email ([90a64cc](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/90a64ccd579bdc1a634f4133d4fdc581506614d1))

## [4.9.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.8.0...v4.9.0) (2024-11-08)


### Features

* **registrar:** allow disabling top menu ([9950a03](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/9950a03115a95551d6a3bc691e101df7a825657a))
* **registrar:** option to hide footer ([0c93ca0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/0c93ca0a37968b4afd4f7b4afa4109450395d1ec))


### Bug Fixes

* **registrar:** fix skip summary ([6933595](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6933595ba8992ae1c14b68cf2740aadcad2c1311))

## [4.8.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.7.1...v4.8.0) (2024-10-24)


### Features

* ux improvements connected to prapproved invites ([ed2dd9b](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/ed2dd9bd3a06b51364e4573a363ffd135a28e53a))

## [4.7.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.7.0...v4.7.1) (2024-09-20)


### Bug Fixes

* vo application checkbox labels ([016a69d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/016a69d13a5e8e7d3563e19efa3b8d399e16f44f))

## [4.7.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.6.0...v4.7.0) (2024-08-28)


### Features

* disable groups user is already member of on embedded ([4461dcf](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/4461dcf01e77ac0bfd32de2b833783ba94969949))
* verbose fail messages on invalid invitation ([6684b85](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6684b850b52ad7ffff1e75513f2e80be94cd6706))

## [4.6.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.5.1...v4.6.0) (2024-08-02)


### Features

* pair application with invitation ([240f278](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/240f278ba30c15c658ade02afa82ef2fdedcb437))

## [4.5.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.5.0...v4.5.1) (2024-06-25)


### Bug Fixes

* **registrar:** handle member lifecycle not alterable case ([28cc262](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/28cc2626ef50f6f4f2ca833af568d7ae2462620e))

## [4.5.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.4.2...v4.5.0) (2024-05-10)


### Features

* **pwdreset:** add analytics to mu template ([e37985d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/e37985dca1bd2cdfec25f21f573b3757a1f96562))
* **registrar:** add analytics to mu template ([d7e222c](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/d7e222ccd154209553118f92a3cc3bff9e4bf5e7))


### Bug Fixes

* unified reading of list config properties ([eeab89d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/eeab89d798aaa2e28850fe52141d89d5d0fe3c2a))

## [4.4.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.4.1...v4.4.2) (2024-04-16)


### Bug Fixes

* handle both 503 a 502 http codes the same ([413099e](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/413099e58f9e01d9e649581804f499d613d6128a))

## [4.4.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.4.0...v4.4.1) (2024-02-16)


### Bug Fixes

* year set to 2024 in footer templates ([16120e5](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/16120e5251e989080dccc7624c0c04a673244041))

## [4.4.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.3.2...v4.4.0) (2024-01-15)


### Features

* allow html in checkbox label ([d921f4d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/d921f4d04571b2602582845f924c9ad2db17dcb5))


### Bug Fixes

* add missing setEnabled methods ([2fb368d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/2fb368d4eb1416376c9b8856db9f547e01c39b55))

## [4.3.2](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.3.1...v4.3.2) (2024-01-02)


### Bug Fixes

* add missing setEnabled methods ([2bbe1bf](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/2bbe1bf36ca417f561d81760415d9f69c58d18bf))

## [4.3.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.3.0...v4.3.1) (2023-11-24)


### Bug Fixes

* change references from GitHub to GitLab ([644a77d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/644a77d66fb39bbbc22d9a4e6d54baa1fc77ebda))
* upload assets as generic package for release ([9c8bb76](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/9c8bb76bb777b6bbad3e961c73c52bc4ec6d61e4))

## [4.3.0](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.3.0) (2023-11-13)


### Features

* empty release ([6e59a62](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6e59a621b94ea6fd6a0754fb3787f2a48e5320d8))


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))
* empty release ([6be575d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6be575db2f2e064dcb9931b33d88a84c036a9cff))
* empty release ([c39a7db](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/c39a7db11241ba5fafd52bfb862edabd4981c81b))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))
* empty release ([6be575d](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/6be575db2f2e064dcb9931b33d88a84c036a9cff))
* empty release ([c39a7db](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/c39a7db11241ba5fafd52bfb862edabd4981c81b))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))
* empty release ([c39a7db](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/c39a7db11241ba5fafd52bfb862edabd4981c81b))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.1](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/compare/v4.2.0...v4.2.1) (2023-11-13)


### Bug Fixes

* empty commit to trigger first GitLab release ([40b4c33](https://gitlab.ics.muni.cz/perun/perun-idm/perun-wui/commit/40b4c33024c8069b791d7616bd8d439d70aba569))

## [4.2.0](https://github.com/CESNET/perun-wui/compare/v4.1.2...v4.2.0) (2023-11-07)


### Features

* backend ssh public key validation ([debc73e](https://github.com/CESNET/perun-wui/commit/debc73e609143f2a6af0d86918a8e3eb3c29bf9d))


### Bug Fixes

* override checkbox text only if not empty ([673a9ac](https://github.com/CESNET/perun-wui/commit/673a9acf1016b0276c0972b0e09d68e622952d2c))
* support translation of Microsoft social IdP name ([a8a7f0d](https://github.com/CESNET/perun-wui/commit/a8a7f0d7202df01e6c896fd9aaa2a16ad6063487))
* use new egi checkin entityid in translations ([92dd20e](https://github.com/CESNET/perun-wui/commit/92dd20ef8a99945d0aa423c30c074af24aa9b1db))

## [4.1.2](https://github.com/CESNET/perun-wui/compare/v4.1.1...v4.1.2) (2023-08-15)
