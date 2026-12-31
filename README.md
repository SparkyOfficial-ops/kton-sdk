# kton: TonConnect 2 for Kotlin

[![Maven Central](https://img.shields.io/maven-central/v/io.github.sparkyofficial-ops/tonconnect)](https://central.sonatype.com/artifact/io.github.sparkyofficial-ops/tonconnect)
[![CI](https://github.com/SparkyOfficial-ops/kton-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/SparkyOfficial-ops/kton-sdk/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/SparkyOfficial-ops/kton-sdk)](https://github.com/SparkyOfficial-ops/kton-sdk/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-sparkyofficial-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/sparkyofficial)

A native [TonConnect 2](https://github.com/ton-blockchain/ton-connect) client without WebView.
The app talks to the wallet directly using X25519 keys, NaCl `crypto_box` matching the official JavaScript SDK, an HTTP SSE bridge, and universal links.

The protocol lives in `commonMain`. The `jvm` and `android` targets share OkHttp, ZXing, and Java 11 bytecode in `src/jvmAndAndroidMain`. An Android module consumes the library as a Kotlin Multiplatform dependency, with the SDK path configured via `sdk.dir` in `local.properties`. Callbacks run off the UI thread, so switch to `Dispatchers.Main` before touching views (`kotlinx-coroutines-android` is included with the Android target).

## Installation

From this repository:

```kotlin
dependencies {
    implementation(project(":tonconnect"))
}
```

From Maven Central:

```kotlin
dependencies {
    implementation("io.github.sparkyofficial-ops:tonconnect:0.1.1")
}
```

In plain Android or JVM projects, use the target artifacts `io.github.sparkyofficial-ops:tonconnect-android:0.1.1` and `io.github.sparkyofficial-ops:tonconnect-jvm:0.1.1`.

Artifacts are also published to [GitHub Packages](https://github.com/sparkyofficial-ops/kton-sdk/packages) and attached to [GitHub Releases](https://github.com/sparkyofficial-ops/kton-sdk/releases).

## Usage

```kotlin
import io.kton.connect.TonConnect
import io.kton.connect.protocol.OutgoingMessage
import io.kton.connect.protocol.TonNetwork

val tonConnect = TonConnect(
    manifestUrl = "https://example.com/tonconnect-manifest.json",
)

val link = tonConnect.connect(wallet)
// Mobile button: context.openWallet(link) opens link.universalUrl.
// QR code: link.qrCode().toSvg() on desktop, link.qrCode().toBitmap() on Android.
// link.qrPayload matches the universal link; link.unifiedUrl uses the tc:// scheme.

tonConnect.onWalletConnected { wallet ->
    println(wallet.address)
}

val boc = tonConnect.sendTransaction(
    OutgoingMessage(
        address = "EQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAM9c",
        amount = "100000000", // nanotons
    ),
    network = TonNetwork.MAINNET,
)

tonConnect.onTransactionSigned { signed ->
    println(signed.bocBase64)
}
```

`sendTransaction` suspends until the wallet signs and emits a `TransactionSigned` event at the same time.

Fetch the wallet list for a platform:

```kotlin
val wallets = tonConnect.wallets(platform = "android")
```

The default catalog is `wallets-v2.json` from [ton-connect/wallets-list](https://github.com/ton-connect/wallets-list). Calling `connect` on a wallet without an SSE bridge (such as a browser-only extension) throws an error, because this client does not embed a WebView JS bridge.

## Session persistence

You can keep a session across app restarts. `StoredSession.secretKeyHex` holds the secret key that decrypts every message in the session. On Android it is stored in `EncryptedSharedPreferences` backed by Android Keystore. On desktop the session file is encrypted with AES-GCM, and on Windows the key is protected with DPAPI.

```kotlin
val androidClient = TonConnect(
    context,
    manifestUrl = "https://example.com/tonconnect-manifest.json",
)

val desktopClient = TonConnect(
    manifestUrl = "https://example.com/tonconnect-manifest.json",
    storage = encryptedSessionStorage(File(System.getProperty("user.home"), ".kton")),
)
```

## Implemented features

- Session encryption with X25519 and NaCl `crypto_box` (`nonce || ciphertext`), compatible with TweetNaCl.
- HTTP bridge via `GET /events` (SSE with `last_event_id` reconnect) and `POST /message`.
- Universal link, custom scheme, and `tc://` links with `v`, `id`, `r`, and `ret` parameters.
- `sendTransaction`, `signData`, `disconnect`, and `connect` / `connect_error` / `disconnect` events.
- Ed25519 `ton_proof` signature verification and public key binding to the wallet address via `walletStateInit`. Supports wallet contracts v2r1 to v5r1, including Tonkeeper and MyTonWallet contracts; connections with unknown contract code are rejected.
- Published to Maven Central as `io.github.sparkyofficial-ops:tonconnect:0.1.1`.

## Building and testing

```bash
./gradlew :tonconnect:jvmTest :tonconnect:testDebugUnitTest
```

On Windows, run `gradlew.bat` instead of `./gradlew`. `jvmTest` tests the protocol and a local bridge server. `testDebugUnitTest` compiles the Android target and runs the shared tests against the Android JVM SDK. Building requires JDK 21 and Android SDK platform 36.

## Support

If this library saves you time, you can support development on [Buy Me a Coffee](https://buymeacoffee.com/sparkyofficial).
