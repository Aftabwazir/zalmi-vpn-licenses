# Third-party notices: Middle East VPN (middleeast.zalmiltd.vpn)

This list covers version 1.6 and later. Middle East VPN includes the open-source software listed below. Each component remains under its own license; the full texts are in the [licenses](licenses) folder. Some components are used only in some versions of the app.

| Component | Version | License | Source |
|---|---|---|---|
| OpenVPN 3 core | ec2e6b34 (unmodified) | [MPL-2.0](licenses/MPL-2.0.txt) | https://github.com/OpenVPN/openvpn3 |
| Asio | 1.38.2 | [BSL-1.0](licenses/Asio-BSL-1.0.txt) | https://github.com/chriskohlhoff/asio |
| fmt | 12.2.0 | [MIT](licenses/fmt-MIT.txt) | https://github.com/fmtlib/fmt |
| LZ4 | 1.9.4 / 1.11.1 | [BSD-2-Clause](licenses/BSD-LZ4.txt) | https://github.com/lz4/lz4 |
| OpenSSL | 4.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/openssl/openssl |
| OpenConnect | 9.21 | [LGPL-2.1](licenses/LGPL-2.1.txt) | https://gitlab.com/openconnect/openconnect |
| GnuTLS (inside OpenConnect) | 3.8.14 | [LGPL-2.1-or-later](licenses/LGPL-2.1.txt) | https://gitlab.com/gnutls/gnutls |
| WireGuard for Android (tunnel) | 1.0.20260102 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/WireGuard/wireguard-android |
| AmneziaWG for Android | 3.1.20260814 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/amnezia-vpn/amneziawg-android |
| AmneziaWG Go | 3.1.20261221 | [MIT](licenses/MIT-amneziawg-go.txt) | https://github.com/amnezia-vpn/amneziawg-go |
| Xray-core | 26.12.22 (unmodified) | [MPL-2.0](licenses/MPL-2.0.txt) | https://github.com/XTLS/Xray-core |
| libXray | — | [MIT](licenses/MIT-libXray.txt) | https://github.com/XTLS/libXray |
| shadowsocks-rust | — | [MIT](licenses/MIT-shadowsocks-rust.txt) | https://github.com/shadowsocks/shadowsocks-rust |
| badvpn tun2socks | — | [BSD-3-Clause](licenses/BSD-badvpn.txt) | https://github.com/shadowsocks/badvpn |
| AppMetrica SDK | 8.6.0 | [MIT](licenses/MIT-AppMetrica.txt) | https://github.com/appmetrica/appmetrica-sdk-android |
| AndroidX, Jetpack Compose, Material Components | — | [Apache-2.0](licenses/Apache-2.0.txt) | https://developer.android.com/jetpack/androidx |
| Gson | 2.15.0 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/google/gson |
| OkHttp | 5.5.1 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/square/okhttp |
| Kotlin coroutines | 1.11.0 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/Kotlin/kotlinx.coroutines |
| Tink (Ed25519 signature check) | — | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/tink-crypto/tink-java |
| Protocol Buffers | 4.37.1 | [BSD-3-Clause](licenses/BSD-Protobuf.txt) | https://github.com/protocolbuffers/protobuf |
| Geist font | — | [SIL OFL 1.1](licenses/OFL-1.1.txt) | https://github.com/vercel/geist-font |
| Nettle (inside OpenConnect) | 4.0 | [LGPL-3.0-or-later](licenses/LGPL-3.0.txt) | https://git.lysator.liu.se/nettle/nettle |
| GMP (inside OpenConnect) | 6.3.0 | [LGPL-3.0-or-later](licenses/LGPL-3.0.txt) | https://gmplib.org |
| Libtasn1 (inside OpenConnect) | 4.21.0 | [LGPL-2.1-or-later](licenses/LGPL-2.1.txt) | https://gitlab.com/gnutls/libtasn1 |
| libxml2 (inside OpenConnect) | 2.15.4 | [MIT](licenses/MIT-libxml2.txt) | https://gitlab.gnome.org/GNOME/libxml2 |
| lwIP (inside tun2socks) | — | [BSD-3-Clause](licenses/BSD-lwIP.txt) | https://savannah.nongnu.org/projects/lwip/ |
| libancillary (inside tun2socks) | — | [BSD-3-Clause](licenses/BSD-libancillary.txt) | https://github.com/shadowsocks/libancillary |
| Okio | — | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/square/okio |
| Go and Rust libraries inside the engines | — | [Various](licenses/Engine-libraries.txt) | — |
| Country flags (Flagpedia) | — | Public domain | https://flagpedia.net/about |
| Google Mobile Ads native templates | — | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/googleads/googleads-mobile-android-native-templates |
| CircleImageView | 3.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/hdodenhof/CircleImageView |
| FastScroll | 2.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) | https://github.com/L4Digital/FastScroll |

## Source code offer (LGPL components)

OpenConnect, GnuTLS, Nettle, GMP and Libtasn1 are distributed in this app under the GNU LGPL. Their source code is available from the upstream links above. For at least three years from the date you received this app, we will also provide the complete corresponding source code of these components, as used in this app, on request at no charge beyond the cost of distribution. Write to the feedback address shown in the app's store listing.

The OpenConnect library (libopenconnect.so, which contains GnuTLS) is shipped as a separate shared library. You may replace it with a modified version built from its source.

The OpenVPN 3 core library (commit ec2e6b347a57d2974f75b36c8483a18a78093979) and Xray-core are used unmodified under the Mozilla Public License 2.0; their source code is available at the links above.

Build details: [OpenVPN 3](licenses/OpenVPN3-NOTICE.txt), [OpenConnect](licenses/OpenConnect-NOTICE.txt). [GPL-3.0](licenses/GPL-3.0.txt) is included only because the LGPL-3.0 text refers to it.
