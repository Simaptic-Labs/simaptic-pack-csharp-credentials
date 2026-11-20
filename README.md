# csharp-credentials

C# credential access modules

## Modules

- `csharp_credentials_sharpsecdump`
- `csharp_credentials_sharplaps`
- `csharp_credentials_adfsdump`
- `csharp_credentials_krbrelayup`
- `csharp_privesc_krbrelayup`

## Sources and licenses

Every vendored source under `pack/module_source/csharp/<tool>/` is pinned to an
upstream commit. See `UPSTREAM.yaml` for full provenance.

<!-- sources:start -->
| Source | Upstream | Commit | License |
|---|---|---|---|
| `pack/module_source/csharp/ADFSDump` | [mandiant/ADFSDump](https://github.com/mandiant/ADFSDump) | [`e55b6f5`](https://github.com/mandiant/ADFSDump/tree/e55b6f52523875eff4ea60ee9560e335c0ce6c8e) | Apache-2.0 |
| `pack/module_source/csharp/KrbRelayUp` | [Dec0ne/KrbRelayUp](https://github.com/Dec0ne/KrbRelayUp) | [`e919f78`](https://github.com/Dec0ne/KrbRelayUp/tree/e919f78afbacdb2c2e86f17267674069a377011c) | none |
| `pack/module_source/csharp/SharpLAPS` | [swisskyrepo/SharpLAPS](https://github.com/swisskyrepo/SharpLAPS) | [`41e468f`](https://github.com/swisskyrepo/SharpLAPS/tree/41e468fce15c025bc4368bdf0d41e137f8f9cd10) | MIT |
| `pack/module_source/csharp/SharpSecDump` | [G0ldenGunSec/SharpSecDump](https://github.com/G0ldenGunSec/SharpSecDump) | [`ef24636`](https://github.com/G0ldenGunSec/SharpSecDump/tree/ef2463688e405fad0fabb001b3d8869db51da0e0) | BSD-3-Clause |

### Reference assemblies

| Assembly | Source | License | Author |
|---|---|---|---|
| `com/Interop.NetFwTypeLib.dll` | upstream `Dec0ne/KrbRelayUp@e919f78a:KrbRelayUp/Interop.NetFwTypeLib.dll` | none | Dec0ne (committed in upstream) |
| `nuget/BouncyCastle/1.8.9/BouncyCastle.Crypto.dll` | NuGet `BouncyCastle@1.8.9` | MIT | Legion of the Bouncy Castle |

<!-- sources:end -->
