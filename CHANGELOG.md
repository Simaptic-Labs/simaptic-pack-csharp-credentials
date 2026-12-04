# Changelog

All notable changes to `empire-pack-csharp-credentials` are documented here, in
the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions
follow [semver](https://semver.org): patch for a module fix, minor for a new
module or option, major for a removed or renamed module or a removed option.

## [1.1.0]

### Added

- New module `csharp_credentials_azuretokencache` (`AzureTokenCache`): extracts cached Azure/Entra ID credentials from MSAL token caches, WAM Token Broker `.tbres` files, and Azure CLI caches using DPAPI decryption.
- New module `csharp_credentials_entraprtcookie` (`EntraPRTCookie`): extracts the Primary Refresh Token (PRT) cookie from Entra-joined devices via BrowserCore native messaging for pass-the-PRT attacks.

## [1.0.0]

### Added

- Initial release: 4 C# credential access / privesc modules.
  - `csharp_credentials_sharpsecdump`: wraps G0ldenGunSec's SharpSecDump for
    remote SAM + LSA secrets dumping via registry hive parsing (BSD-3).
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1376
  - `csharp_credentials_sharplaps`: wraps swisskyrepo's SharpLAPS for reading
    LAPS local-admin passwords from AD LDAP (MIT).
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1383
  - `csharp_credentials_adfsdump`: wraps Mandiant's ADFSDump for AD FS
    signing cert + config dump enabling GoldenSAML (Apache-2.0).
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1417
  - `csharp_credentials_krbrelayup`: wraps Dec0ne's KrbRelayUp for Kerberos
    relay local privilege escalation via RBCD/ShadowCreds/ADCS (license TBD).
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1378

### Deferred

- `csharp_credentials_farmer` (mlcsec/Farmer). Upstream repo
  `github.com/mlcsec/Farmer` returns 404 (repo removed or renamed).
  Alternative `mgeeky/SharpWebServer` is GPL-3 and incompatible with pack
  distribution. Deferred until a permissive-license upstream is identified.
  Tracks https://github.com/BC-SECURITY/Empire-Sponsors/issues/1401
