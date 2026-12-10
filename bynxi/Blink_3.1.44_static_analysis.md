# Blink Charging: application interoperability

Technical investigation • Android v3.1.44 (build 2560) • 10 December 2026

## Executive finding

The charging-code UI requests a code from a backend; it does not locally calculate one. The Android client uses React Native, Hermes, Axios, account authentication and Firebase App Check with Google Play Integrity. A tethered physical phone is not an established requirement. A virtual Android device might run the original app, but acceptance depends on server-side policy that static analysis cannot reveal.

## 1. Specimen and provenance

| Property               | Observed value                         |
| ---------------------- | -------------------------------------- |
| Package                | com.blinknetwork.mobile2               |
| Version / build        | 3.1.44 / 2560 (APKM metadata)          |
| Minimum Android        | API 29 (Android 10), per APKM metadata |
| Architecture splits    | arm64-v8a, armeabi-v7a, x86, x86_64    |
| Main executable asset  | base.apk → assets/index.android.bundle |
| Bundle length / format | 8,094,708 bytes / Hermes HBC v96       |

Bundle SHA-256:

`19e0e05d23a509c3fe57bef215913a5bc6e55ec721f5d5c8b351f7709b747a0c`

APKM SHA-256:

`707f99459588c141626e50cfbcc03928d7ec200e1af121ebdb5bb28b1f1de77a`

## 2. Identification and method

The arm64 split contains libhermes.so, libhermestooling.so, libreactnative.so and libreactnativemmkv.so. The bundle starts c6 1f bc 03 c1 03 19 1f 60 00 00 00: Hermes magic followed by version 96, little-endian. Earlier manual decoding was followed by hermes-dec from the uploaded ZIP (commit 2e796663e1fedb93dca51060797ebf3327b3fedb). Selected functions were disassembled again for this report. No production request, live login, or emulator run was performed.

## 3. Charging-code control flow and recovered source

Offsets below are hexadecimal byte offsets in the uncompressed Hermes bundle. Offsets prefixed with + are relative to the start of the named function. Function IDs are Hermes table indices, not Metro module IDs.

| Function / role       | ID    | Offset   | Bytes |
| --------------------- | ----- | -------- | ----- |
| Metro module factory  | 29351 | 0x78d6a7 | 414   |
| Setting component     | 29353 | 0x78d845 | 5746  |
| generateBlinkCode     | 29382 | 0x78ff1e | 98    |
| Success callback      | 29383 | 0x78ff80 | 104   |
| Failure callback      | 29384 | 0x365e8e | 4     |
| Config module factory | 13010 | 0x4ddd36 | 23    |
| POST generator body   | 13481 | 0x4e6e69 | 166   |

### Full manual reconstruction: generateBlinkCode

The following is the original detailed reconstruction, not an abstract substitute. The names `config`, `props`, `modalRef`, `require`, and `dependencies` are inferred; literal property names and strings are from the bytecode. Offsets in comments are relative to the function named immediately above them. See Appendix A for the actual instructions, including operands and string IDs.

```javascript
// Function 29382: generateBlinkCode
// Bundle offset 0x78ff1e | 98 bytes | 18 registers
// Child functions: 29383, 29384
function generateBlinkCode() {
    // +0x00 CreateEnvironment; +0x02 GetEnvironment depth 1
    // +0x05–0x20: load require and dependency array, resolve import
    const { postMethod } = require(dependencies[27]);

    postMethod(
        config.default.createBlinkCode, // +0x21, +0x25, +0x2a
        "",                             // +0x30
        "Generating Blink code",        // +0x34
        "Account"                       // +0x38
    ).then(response => {                // +0x42–0x50
        // Function 29383 | 0x78ff80 | 104 bytes | 13 registers
        // Offsets now relative to callback
        if (response?.data?.code) {     // +0x00–0x19
            // +0x36–0x63: read props.navigation.navigate
            props.navigation.navigate("CreateCode", {
                blinkData: response.data, // +0x49, +0x4e
                fromSettings: true        // +0x53, +0x55
            });                          // +0x5a, +0x5e
        } else {
            modalRef.current?.show();   // +0x1a–0x35
        }
        // +0x64–0x67: return undefined
    }).catch(() => {                    // parent +0x51–0x5f
        // Function 29384 | 0x365e8e | 4 bytes | 1 register
        // +0x00 LoadConstUndefined; +0x02 Ret
    });
    // +0x60 Ret (undefined); does not return the promise
}
```

The response supplies the displayed code. There is no local code-generation arithmetic in this function. The success path checks for a truthy `response.data.code`; a missing code leads to a modal. The rejection handler is empty. The request helper receives the empty string as its data argument; the actual wire encoding has not been observed.

### Captured environment and Metro dependency graph

The enclosing functions were located by finding the instructions that create their closures. Hermes `GetEnvironment` selects an outer scope, and `LoadFromEnvironment` reads a numbered slot. The outer factory has eight Hermes parameters including implicit `this` and seven Metro arguments.

```javascript
// Function 29351 | 0x78d6a7 | 414 bytes | 21 registers
// Selected statements, not the whole original factory
function factory(global, require, importDefault, importAll,
                 module, exports, dependencies) {
    // +0x00 CreateEnvironment
    // +0x0b StoreToEnvironment slot 0 = require
    // +0x0f StoreToEnvironment slot 1 = dependencies
    const interop = require(dependencies[0]); // +0x18–0x24
    // +0x118–0x12c: environment slot 12
    const config = interop(require(dependencies[11]));
    // ... other imports ...
    // +0x191 CreateClosure; +0x196 exports.default assignment
    exports.default = function Setting(props) {
        // Function 29353 | 0x78d845 | 5746 bytes | 64 registers
        // +0x05: environment slot 0 = props
        const modalRef = React.useRef(); // +0x2da–0x2e6; slot 23
        // ... other component logic ...
        // +0xb11: CreateClosure 29382
        function generateBlinkCode() { /* see above */ }
    };
}
```

`interop` appears to be a Babel default-import helper. The factory also defines `_interopRequireWildcard` (29352) at +0x13. Correction to an earlier annotation: the dependency-11 load begins at +0x118, not +0x119; the `useRef` property lookup begins at +0x2da, not +0x2dc.

The earlier manual decoding located module registration at absolute bundle offset `0x363ec7` and interpreted the serialized literal dependency array as follows:

```javascript
__d(factory29351, 2805, [
    1, 350, 34, 649, 72, 2, 521,
    1939, 2068, 544, 928, 1178, 1621,
    1846, 570, 2806, 241, 1151, 624,
    1179, 2074, 2289, 546, 601, 1625,
    1839, 1335, 1208, 1336, 1217,
    1196, 1341, 2051, 659, 1233
]);
```

| Dependency | Metro module ID | Hermes factory ID |
| --- | ---: | ---: |
| dependencies[11] (config) | 1178 | 13010 |
| dependencies[27] (HTTP helpers) | 1208 | 13457 |

```javascript
// Function 13010 | 0x4ddd36 | 23 bytes | 2 registers
// +0x00 NewObjectWithBuffer (131 entries)
// +0x0d PutById "exports"
module.exports = {
    // ... 130 other properties ...
    createBlinkCode: "mobile/v1/blink-codes/users"
};
```

The full config object is stored in the serialized literal buffers, not in the 23-byte instruction sequence. The plural `users` is the decoded config value; an earlier initial string search reported a singular substring. The full disassembler listing is in the appendix.

## 4. Networking and authentication

| Function / role        | ID    | Offset   | Bytes |
| ---------------------- | ----- | -------- | ----- |
| Axios client factory   | 13866 | 0x4eeb19 | 339   |
| Request interceptor    | 13872 | 0x4eed1e | 626   |
| Auth context provider  | 12048 | 0x4c8a1d | 668   |
| Sign-in implementation | 12052 | 0x4c8cf2 | 397   |
| Auth store factory     | 13203 | 0x4e1404 | 171   |
| setTokens              | 13205 | 0x4e14ec | 42    |
| refresh                | 13447 | 0x4e6159 | 336   |

### Async wrappers and reconstructed POST helper

| Role | ID | Bundle offset | Bytes | Registers |
| --- | ---: | --- | ---: | ---: |
| Wrapper factory | 13479 | 0x4e6e3b | 37 | 12 |
| Generator factory | 13480 | 0x4e6e60 | 9 | 1 |
| Generator body | 13481 | 0x4e6e69 | 166 | 23 |
| Named postMethod wrapper | 13482 | 0x3f26dd | 29 | 13 |

The factory creates a generator closure, applies the async helper, and captures the result in its environment. The named wrapper forwards its arguments. Multiple functions share identical wrapper bytecode offsets, which does not imply that their enclosing environments are identical.

```javascript
// Function 13481 | 0x4e6e69 | 166 bytes | 23 registers
// Babel generator machinery collapsed into async/await.
async function postMethod(
    path, body, description, screen,
    timeout = 45000                  // +0x1e–0x43
) {
    const baseURL = config.default.API_BASE_URL; // +0x46–0x57
    try {
        return await client.default({ // +0x58–0x92; environment slot 7
            method: "POST",           // +0x63, +0x67
            url: baseURL + path,      // +0x6c, +0x70
            data: body,               // +0x75
            timeout: timeout          // +0x79
        });                           // +0x7e call, +0x83 yield
    } catch (error) {
        return catchAPIError(         // +0x93–0xa2, environment slot 9
            error, description, screen
        );
    }
}
```

`catchAPIError` is an inferred descriptive name for the captured error handler. The exception table covers +0x58 to +0x8d and targets +0x93. Earlier inspection found `https://apigw.blinknetwork.com/` in DEX and the Android resource table; the mapping from `API_BASE_URL` to a runtime value was not fully verified. No production request was executed.

### Axios client factory

Module 1236, Hermes function 13866, offset 0x4eeb19, 339 bytes, 20 registers:

```javascript
const client = axios.create({       // +0xc3–0xea
    timeout: 45000,                 // +0xcf, +0xd5
    headers: {
        "Content-Type": "application/json" // +0xdc–0xe5
    }
});
client.interceptors.request.use(/* ... */);   // +0x101–0x120
client.interceptors.response.use(/* ... */);  // +0x121–0x14a
exports.default = client;                     // +0x14b
```

The request callback wrapper is 13870; the response callbacks are 13875 and 13880. The factory also creates `trackStatus` and `checkHowMany5xxToTrack` closures. Request interceptor implementation: 13872, 0x4eed1e, 626 bytes, 21 registers.

| Relative offset | Interpretation |
| --- | --- |
| +0x02f | updateGuestUrl |
| +0x052 | Read auth store |
| +0x0ba | Bearer token handling |
| +0x0dd | setCommonHeaders |
| +0x14c | Firebase getIdToken |
| +0x1d0 | Read App Check header for latest-header state |
| +0x215 | Performance metric |

The request interceptor includes conditional guest/user URL handling, account credentials, common headers, Firebase identity, App Check references and performance monitoring. `X-Firebase-IdToken` and `X-Firebase-AppCheck` are observed identifiers. The latter read is not itself evidence that this particular function obtains an App Check token. These are not seven independent mandatory processing steps. Presence of a header is not evidence that the server requires it. The exact behavior of `setCommonHeaders`, credential renewal, and server policy was not fully reconstructed.

### Three distinct authentication concepts

| Layer                   | Purpose                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| Account authorization   | Keycloak-style sign-in and token refresh. authorize() and token fields are present in the sign-in bytecode. |
| Firebase Authentication | Separate user identity credential; not equivalent to application attestation.                               |
| Firebase App Check      | App/device authenticity evidence supplied through a configured provider.                                    |

The earlier trace identified a Zustand persistent store backed by MMKV; the disassembly confirms an auth store and token-setting function. Persisted account state is not sufficient evidence that a standalone client can authenticate. Token expiry, account authorization, Firebase identity, and integrity verification remain separate concerns.

### Authentication functions and persistent state

| Function / role | ID | Bundle offset | Bytes |
| --- | ---: | --- | ---: |
| AuthContextProvider | 12048 | 0x4c8a1d | 668 |
| Sign-in implementation | 12052 | 0x4c8cf2 | 397 |
| Login handler implementation | 19100 | 0x5bb1cf | 992 |
| App update check implementation | 20174 | 0x5de83b | 787 |
| CreateCode component | 29061 | 0x77757c | 1386 |

Earlier interpretation: Blink uses Keycloak-style primary login in conjunction with Firebase. The sign-in flow calls `authorize()` and processes account tokens. Zustand persistence uses a JSON storage adapter associated with MMKV; the store factory contains `auth-storage` (+0x63), `createJSONStorage` (+0x74) and `partialize` (+0x89). The observed token setter, function 13205, offset 0x4e14ec, 42 bytes, maps its three parameters to `idToken` (+0x0c), `accessToken` (+0x14) and `refreshToken` (+0x1c), then passes the object to the captured state setter (+0x23). A distinct refresh function was identified at 13447. These observations do not establish a usable standalone session or a complete token-refresh specification. The earlier claim that the three fields were persisted should be read in conjunction with the actual persistence selector; no runtime storage was inspected.

### Provisional launch-to-code flow

Application initialization → splash and version/onboarding checks → session restoration or sign-in → dashboard data loading → Account / Setting → charging-code request → CreateCode display. Only selected portions have been traced; the startup network sequence, all refresh conditions, and complete screen navigation remain unverified.

## 5. App Check and the phone question

App Check initialization: function 5078, bundle offset 0x4036a8, 211 bytes. The following offsets were rechecked directly against the disassembly.

| Relative offset | Observed operation                              |
| --------------- | ----------------------------------------------- |
| +0x0033         | Look up newReactNativeFirebaseAppCheckProvider  |
| +0x0047         | Load playIntegrity for Android                  |
| +0x006b         | Load appAttestWithDeviceCheckFallback for Apple |
| +0x00a7         | Look up initializeAppCheck                      |
| +0x00b6         | Set isTokenAutoRefreshEnabled                   |

The app delegates attestation to React Native Firebase, the native Firebase SDK and Google Play Integrity. App Check tokens are distinct from APK publication signatures and account tokens. The APK does not reveal the Firebase project’s configured integrity verdict requirements or the custom backend’s enforcement decisions.

### Deployment options

| Option                         | Assessment                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Independent desktop client     | Requires an authorized authentication mechanism supported by Blink; not established here.               |
| Original app in Android VM     | Worth evaluating through normal app use. VM launch and service acceptance are separate.                 |
| Original app on tethered phone | A fallback if a genuine supported physical device is required; desktop may automate its user interface. |

Google documents configurable app recognition, licensing and device integrity requirements. Its documented virtual-integrity verdict is limited to Google Play Games on PC, not a blanket guarantee for standard Android emulators. Hardware inspection alone does not establish an ability to produce valid attestations.

## 6. Tooling and proposed experiments

Initial Git/pip/npm installation attempts for hermes-dec, hermes-decomp, hasmer, hermes_rs and official Hermes failed due to network/DNS restrictions. A small Python parser was used first, with the Hermes opcode definitions. The user-uploaded hermes-dec ZIP then ran directly and was used for the subsequent disassemblies. The tool supports v96; the observed results were disassembly and manual pseudocode, not a successful round-trip assembly. HASM dialects differ: hasmer and hermes-decomp have assembler support, hermes_rs has binary assembly support, and official Hermes has hbcdump. These were earlier tooling findings, not verified successful installations or round trips.

Initial inventory: base.apk contains classes.dex, classes2.dex, classes3.dex and assets/index.android.bundle. String searches found generateBlinkCode, getBlinkCode, blinkCodeWillExpireAt, blinkCodeWillExpireIn, blinkCodeGenerated, onlyOneBlinkCodeCanBeActiveAtTime and a mobile/v1/blink-codes/user substring. The decoded config gives the complete plural path above.

The record/replay proposal was to instrument an Axios adapter in a controlled mock environment, redact credentials and live codes, and use synthetic or sanitized responses. Native Firebase traffic may not traverse Axios. No instrumentation, binary patch, reassembly, emulator launch or production test was performed. A previous experimental Python-client sketch was an untested design proposal rather than decompiled application source; it is not reproduced as an executable client in this static-analysis report.

## Next steps and limitations

First, check ordinary installation and execution of the unmodified app in an emulator, without changing integrity checks. For a distributable independent client, seek Blink-supported interoperability or an authorized test environment. Continue static study or mock-server replay using synthetic responses. No actual account credentials, live code, attestation bypass procedure or production test result is included in this report.

## References and tooling

Uploaded APKM and hermes-dec source ZIP; conversation analysis, 10 December 2026.

https://github.com/P1sec/hermes-dec

https://firebase.google.com/docs/app-check/android/play-integrity-provider

https://firebase.google.com/docs/app-check/android/custom-resource

https://developer.android.com/games/playgames/integrity

## Appendix A. Retained original disassembly

This appendix preserves the disassembly for every distinct function for which a listing remains in the working logs. The detailed hermes-dec listings are preferred where available; otherwise the earlier parser's instruction representations are retained. Listings include functions that were examined but never completely interpreted. They are not all fully decompiled. Offsets are hexadecimal and relative to each function unless explicitly noted. The original source names are unavailable.

**107 distinct function listings.**

### Function 29382 — retained listing (selected.txt)

```text
=> [Function #29382 "generateBlinkCode" of 98 bytes]: 1 params, frame size=18, strict=0, exc handler=0, debug info=0  @ offset 0x0078ff1e

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 1>
==> 00000002: <GetEnvironment>: <Reg8: 2, UInt8: 1>
==> 00000005: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 0>
==> 00000009: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 1>
==> 0000000d: <LoadConstUInt8>: <Reg8: 0, UInt8: 27>
==> 00000010: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 0>
==> 00000014: <LoadConstUndefined>: <Reg8: 0>
==> 00000016: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 0000001b: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 1, string_id: 46052>  # String: 'postMethod' (Identifier)
==> 00000021: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 12>
==> 00000025: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 2, string_id: 122>  # String: 'default' (Identifier)
==> 0000002a: <GetById>: <Reg8: 10, Reg8: 2, UInt8: 3, string_id: 43219>  # String: 'createBlinkCode' (Identifier)
==> 00000030: <LoadConstString>: <Reg8: 9, string_id: 33288>  # String: '' (Identifier)
==> 00000034: <LoadConstString>: <Reg8: 8, string_id: 10887>  # String: 'Generating Blink code' (String)
==> 00000038: <LoadConstString>: <Reg8: 7, string_id: 7500>  # String: 'Account' (String)
==> 0000003c: <LoadConstUndefined>: <Reg8: 11>
==> 0000003e: <Call>: <Reg8: 4, Reg8: 6, UInt8: 5>
==> 00000042: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 4, string_id: 238>  # String: 'then' (Identifier)
==> 00000047: <CreateClosure>: <Reg8: 2, Reg8: 1, function_id: 29383>  # Function: [#29383  of 104 bytes]: 2 params @ offset 0x0078ff80
==> 0000004c: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 2>
==> 00000051: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 5, string_id: 95>  # String: 'catch' (Identifier)
==> 00000056: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 29384>  # Function: [#29384  of 4 bytes]: 2 params @ offset 0x00365e8e
==> 0000005b: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
==> 00000060: <Ret>: <Reg8: 0>
```

### Function 29383 — retained listing (selected.txt)

```text
=> [Function #29383 "" of 104 bytes]: 2 params, frame size=13, strict=0, exc handler=0, debug info=0  @ offset 0x0078ff80

Bytecode listing:

==> 00000000: <LoadParam>: <Reg8: 0, UInt8: 1>
==> 00000003: <LoadConstNull>: <Reg8: 1>
==> 00000005: <JEqual>: <Addr8: 21, Reg8: 0, Reg8: 1>  # Address: 0000001a
==> 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 121>  # String: 'data' (Identifier)
==> 0000000e: <JEqual>: <Addr8: 12, Reg8: 2, Reg8: 1>  # Address: 0000001a
==> 00000012: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 2, string_id: 100>  # String: 'code' (Identifier)
==> 00000017: <JmpTrue>: <Addr8: 31, Reg8: 2>  # Address: 00000036
==> 0000001a: <GetEnvironment>: <Reg8: 2, UInt8: 1>
==> 0000001d: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 23>
==> 00000021: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 3, string_id: 105>  # String: 'current' (Identifier)
==> 00000026: <JEqual>: <Addr8: 62, Reg8: 2, Reg8: 1>  # Address: 00000064
==> 0000002a: <GetById>: <Reg8: 1, Reg8: 2, UInt8: 4, string_id: 34434>  # String: 'show' (Identifier)
==> 00000030: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 2>
==> 00000034: <Jmp>: <Addr8: 48>  # Address: 00000064
==> 00000036: <GetEnvironment>: <Reg8: 1, UInt8: 1>
==> 00000039: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 0>
==> 0000003d: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 5, string_id: 88>  # String: 'navigation' (Identifier)
==> 00000042: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 6, string_id: 196>  # String: 'navigate' (Identifier)
==> 00000047: <NewObject>: <Reg8: 1>
==> 00000049: <GetByIdShort>: <Reg8: 0, Reg8: 0, UInt8: 1, string_id: 121>  # String: 'data' (Identifier)
==> 0000004e: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 46414>  # String: 'blinkData' (Identifier)
==> 00000053: <LoadConstTrue>: <Reg8: 0>
==> 00000055: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 52585>  # String: 'fromSettings' (Identifier)
==> 0000005a: <LoadConstString>: <Reg8: 0, string_id: 11643>  # String: 'CreateCode' (String)
==> 0000005e: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
==> 00000064: <LoadConstUndefined>: <Reg8: 0>
==> 00000066: <Ret>: <Reg8: 0>
```

### Function 29384 — retained listing (selected.txt)

```text
=> [Function #29384 "" of 4 bytes]: 2 params, frame size=1, strict=0, exc handler=0, debug info=0  @ offset 0x00365e8e

Bytecode listing:

==> 00000000: <LoadConstUndefined>: <Reg8: 0>
==> 00000002: <Ret>: <Reg8: 0>
```

### Function 29351 — retained listing (selected.txt)

```text
=> [Function #29351 "" of 414 bytes]: 8 params, frame size=21, strict=0, exc handler=0, debug info=0  @ offset 0x0078d6a7

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 1>
==> 00000002: <LoadParam>: <Reg8: 4, UInt8: 2>
==> 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
==> 00000008: <LoadParam>: <Reg8: 5, UInt8: 7>
==> 0000000b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 4>
==> 0000000f: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 5>
==> 00000013: <CreateClosure>: <Reg8: 7, Reg8: 1, function_id: 29352>  # Function: [#29352 _interopRequireWildcard of 302 bytes]: 3 params @ offset 0x006e88f8
==> 00000018: <LoadConstZero>: <Reg8: 0>
==> 0000001a: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 0>
==> 0000001e: <LoadConstUndefined>: <Reg8: 0>
==> 00000020: <Call2>: <Reg8: 6, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000025: <GetGlobalObject>: <Reg8: 3>
==> 00000027: <TryGetById>: <Reg8: 10, Reg8: 3, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
==> 0000002d: <GetByIdShort>: <Reg8: 9, Reg8: 10, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
==> 00000032: <NewObject>: <Reg8: 8>
==> 00000034: <LoadConstTrue>: <Reg8: 3>
==> 00000036: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 3, string_id: 252>  # String: 'value' (Identifier)
==> 0000003a: <LoadConstString>: <Reg8: 3, string_id: 60>  # String: '__esModule' (Identifier)
==> 0000003e: <Call4>: <Reg8: 3, Reg8: 9, Reg8: 10, Reg8: 2, Reg8: 3, Reg8: 8>
==> 00000045: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 0000004b: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
==> 0000004e: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000052: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000057: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 0000005c: <StoreToEnvironment>: <Reg8: 1, UInt8: 2, Reg8: 3>
==> 00000060: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
==> 00000063: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000067: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 0000006c: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000071: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
==> 00000075: <LoadConstUInt8>: <Reg8: 3, UInt8: 3>
==> 00000078: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 0000007c: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000081: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000086: <StoreToEnvironment>: <Reg8: 1, UInt8: 4, Reg8: 3>
==> 0000008a: <LoadConstUInt8>: <Reg8: 3, UInt8: 4>
==> 0000008d: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000091: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000096: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 0, Reg8: 3>
==> 0000009b: <StoreToEnvironment>: <Reg8: 1, UInt8: 5, Reg8: 3>
==> 0000009f: <LoadConstUInt8>: <Reg8: 3, UInt8: 5>
==> 000000a2: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 000000a6: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 000000ab: <StoreToEnvironment>: <Reg8: 1, UInt8: 6, Reg8: 3>
==> 000000af: <LoadConstUInt8>: <Reg8: 3, UInt8: 6>
==> 000000b2: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 000000b6: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 000000bb: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 000000c0: <StoreToEnvironment>: <Reg8: 1, UInt8: 7, Reg8: 3>
==> 000000c4: <LoadConstUInt8>: <Reg8: 3, UInt8: 7>
==> 000000c7: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 000000cb: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 000000d0: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 000000d5: <StoreToEnvironment>: <Reg8: 1, UInt8: 8, Reg8: 3>
==> 000000d9: <LoadConstUInt8>: <Reg8: 3, UInt8: 8>
==> 000000dc: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 000000e0: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 000000e5: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 000000ea: <StoreToEnvironment>: <Reg8: 1, UInt8: 9, Reg8: 3>
==> 000000ee: <LoadConstUInt8>: <Reg8: 3, UInt8: 9>
==> 000000f1: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 000000f5: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 000000fa: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 0, Reg8: 3>
==> 000000ff: <StoreToEnvironment>: <Reg8: 1, UInt8: 10, Reg8: 3>
==> 00000103: <LoadConstUInt8>: <Reg8: 3, UInt8: 10>
==> 00000106: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 0000010a: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 0000010f: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000114: <StoreToEnvironment>: <Reg8: 1, UInt8: 11, Reg8: 3>
==> 00000118: <LoadConstUInt8>: <Reg8: 3, UInt8: 11>
==> 0000011b: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 0000011f: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000124: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000129: <StoreToEnvironment>: <Reg8: 1, UInt8: 12, Reg8: 3>
==> 0000012d: <LoadConstUInt8>: <Reg8: 3, UInt8: 12>
==> 00000130: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000134: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000139: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 0000013e: <StoreToEnvironment>: <Reg8: 1, UInt8: 13, Reg8: 3>
==> 00000142: <LoadConstUInt8>: <Reg8: 3, UInt8: 13>
==> 00000145: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000149: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 0000014e: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000153: <StoreToEnvironment>: <Reg8: 1, UInt8: 14, Reg8: 3>
==> 00000157: <LoadConstUInt8>: <Reg8: 3, UInt8: 14>
==> 0000015a: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 0000015e: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000163: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 00000168: <StoreToEnvironment>: <Reg8: 1, UInt8: 15, Reg8: 3>
==> 0000016c: <LoadConstUInt8>: <Reg8: 3, UInt8: 15>
==> 0000016f: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000173: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 00000178: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
==> 0000017d: <StoreToEnvironment>: <Reg8: 1, UInt8: 16, Reg8: 3>
==> 00000181: <LoadConstUInt8>: <Reg8: 3, UInt8: 16>
==> 00000184: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
==> 00000188: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
==> 0000018d: <StoreToEnvironment>: <Reg8: 1, UInt8: 17, Reg8: 3>
==> 00000191: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 29353>  # Function: [#29353 Setting of 5746 bytes]: 2 params @ offset 0x0078d845
==> 00000196: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 0000019c: <Ret>: <Reg8: 0>
```

### Function 29353 — retained listing (more.txt)

```text
=> [Function #29353 "Setting" of 5746 bytes]: 2 params, frame size=64, strict=0, exc handler=0, debug info=0  @ offset 0x0078d845

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 15>
==> 00000002: <LoadParam>: <Reg8: 0, UInt8: 1>
==> 00000005: <StoreToEnvironment>: <Reg8: 15, UInt8: 0, Reg8: 0>
==> 00000009: <GetEnvironment>: <Reg8: 12, UInt8: 0>
==> 0000000c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 5>
==> 00000010: <GetByIdShort>: <Reg8: 2, Reg8: 5, UInt8: 1, string_id: 246>  # String: 'useContext' (Identifier)
==> 00000015: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 0>
==> 00000019: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 1>
==> 0000001d: <LoadConstUInt8>: <Reg8: 0, UInt8: 17>
==> 00000020: <GetByVal>: <Reg8: 1, Reg8: 7, Reg8: 0>
==> 00000024: <LoadConstUndefined>: <Reg8: 3>
==> 00000026: <Call2>: <Reg8: 1, Reg8: 6, Reg8: 3, Reg8: 1>
==> 0000002b: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 2, string_id: 49787>  # String: 'AuthContext' (Identifier)
==> 00000031: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
==> 00000036: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 3, string_id: 43845>  # String: 'logoutOnTokenExpire' (Identifier)
==> 0000003c: <StoreToEnvironment>: <Reg8: 15, UInt8: 1, Reg8: 1>
==> 00000040: <LoadConstUInt8>: <Reg8: 1, UInt8: 18>
==> 00000043: <GetByVal>: <Reg8: 2, Reg8: 7, Reg8: 1>
==> 00000047: <Call2>: <Reg8: 2, Reg8: 6, Reg8: 3, Reg8: 2>
==> 0000004c: <GetById>: <Reg8: 2, Reg8: 2, UInt8: 4, string_id: 54358>  # String: 'useTranslation' (Identifier)
==> 00000052: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 3>
==> 00000056: <GetByIdShort>: <Reg8: 17, Reg8: 2, UInt8: 5, string_id: 2>  # String: 't' (Identifier)
==> 0000005b: <StoreToEnvironment>: <Reg8: 15, UInt8: 2, Reg8: 17>
==> 0000005f: <LoadFromEnvironment>: <Reg8: 2, Reg8: 12, UInt8: 4>
==> 00000063: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000068: <Call1>: <Reg8: 9, Reg8: 4, Reg8: 3>
==> 0000006c: <GetById>: <Reg8: 8, Reg8: 9, UInt8: 7, string_id: 46213>  # String: 'getValue' (Identifier)
==> 00000072: <LoadConstString>: <Reg8: 4, string_id: 53552>  # String: 'is_hq200_enabled' (Identifier)
==> 00000076: <Call2>: <Reg8: 8, Reg8: 8, Reg8: 9, Reg8: 4>
==> 0000007b: <GetById>: <Reg8: 4, Reg8: 8, UInt8: 8, string_id: 38261>  # String: 'asBoolean' (Identifier)
==> 00000081: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 8>
==> 00000085: <StoreToEnvironment>: <Reg8: 15, UInt8: 3, Reg8: 4>
==> 00000089: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000008e: <Call1>: <Reg8: 8, Reg8: 2, Reg8: 3>
==> 00000092: <GetById>: <Reg8: 4, Reg8: 8, UInt8: 7, string_id: 46213>  # String: 'getValue' (Identifier)
==> 00000098: <LoadConstString>: <Reg8: 2, string_id: 25526>  # String: 'isMessageCenterToBeShown' (String)
==> 0000009c: <Call2>: <Reg8: 4, Reg8: 4, Reg8: 8, Reg8: 2>
==> 000000a1: <GetById>: <Reg8: 2, Reg8: 4, UInt8: 8, string_id: 38261>  # String: 'asBoolean' (Identifier)
==> 000000a7: <Call1>: <Reg8: 4, Reg8: 2, Reg8: 4>
==> 000000ab: <GetByIdShort>: <Reg8: 2, Reg8: 5, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 000000b0: <LoadConstString>: <Reg8: 30, string_id: 33288>  # String: '' (Identifier)
==> 000000b4: <Call2>: <Reg8: 9, Reg8: 2, Reg8: 3, Reg8: 30>
==> 000000b9: <LoadFromEnvironment>: <Reg8: 2, Reg8: 12, UInt8: 3>
==> 000000bd: <GetByIdShort>: <Reg8: 8, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000000c2: <LoadConstUInt8>: <Reg8: 11, UInt8: 2>
==> 000000c5: <Call3>: <Reg8: 9, Reg8: 8, Reg8: 3, Reg8: 9, Reg8: 11>
==> 000000cb: <LoadConstZero>: <Reg8: 50>
==> 000000cd: <GetByVal>: <Reg8: 39, Reg8: 9, Reg8: 50>
==> 000000d1: <LoadConstUInt8>: <Reg8: 8, UInt8: 1>
==> 000000d4: <GetByVal>: <Reg8: 9, Reg8: 9, Reg8: 8>
==> 000000d8: <StoreToEnvironment>: <Reg8: 15, UInt8: 4, Reg8: 9>
==> 000000dc: <GetByIdShort>: <Reg8: 9, Reg8: 5, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 000000e1: <Call2>: <Reg8: 10, Reg8: 9, Reg8: 3, Reg8: 30>
==> 000000e6: <GetByIdShort>: <Reg8: 9, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000000eb: <Call3>: <Reg8: 9, Reg8: 9, Reg8: 3, Reg8: 10, Reg8: 11>
==> 000000f1: <GetByVal>: <Reg8: 38, Reg8: 9, Reg8: 50>
==> 000000f5: <GetByVal>: <Reg8: 9, Reg8: 9, Reg8: 8>
==> 000000f9: <StoreToEnvironment>: <Reg8: 15, UInt8: 5, Reg8: 9>
==> 000000fd: <GetByIdShort>: <Reg8: 9, Reg8: 5, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 00000102: <Call2>: <Reg8: 10, Reg8: 9, Reg8: 3, Reg8: 30>
==> 00000107: <GetByIdShort>: <Reg8: 9, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000010c: <Call3>: <Reg8: 9, Reg8: 9, Reg8: 3, Reg8: 10, Reg8: 11>
==> 00000112: <GetByVal>: <Reg8: 40, Reg8: 9, Reg8: 50>
==> 00000116: <StoreToEnvironment>: <Reg8: 15, UInt8: 6, Reg8: 40>
==> 0000011a: <GetByVal>: <Reg8: 9, Reg8: 9, Reg8: 8>
==> 0000011e: <StoreToEnvironment>: <Reg8: 15, UInt8: 7, Reg8: 9>
==> 00000122: <GetByIdShort>: <Reg8: 9, Reg8: 5, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 00000127: <Call2>: <Reg8: 9, Reg8: 9, Reg8: 3, Reg8: 30>
==> 0000012c: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000131: <Call3>: <Reg8: 2, Reg8: 2, Reg8: 3, Reg8: 9, Reg8: 11>
==> 00000137: <GetByVal>: <Reg8: 43, Reg8: 2, Reg8: 50>
==> 0000013b: <StoreToEnvironment>: <Reg8: 15, UInt8: 8, Reg8: 43>
==> 0000013f: <GetByVal>: <Reg8: 2, Reg8: 2, Reg8: 8>
==> 00000143: <StoreToEnvironment>: <Reg8: 15, UInt8: 9, Reg8: 2>
==> 00000147: <GetByIdShort>: <Reg8: 9, Reg8: 5, UInt8: 1, string_id: 246>  # String: 'useContext' (Identifier)
==> 0000014c: <LoadConstUInt8>: <Reg8: 2, UInt8: 19>
==> 0000014f: <GetByVal>: <Reg8: 2, Reg8: 7, Reg8: 2>
==> 00000153: <Call2>: <Reg8: 2, Reg8: 6, Reg8: 3, Reg8: 2>
==> 00000158: <GetById>: <Reg8: 2, Reg8: 2, UInt8: 10, string_id: 47377>  # String: 'LocationContext' (Identifier)
==> 0000015e: <Call2>: <Reg8: 2, Reg8: 9, Reg8: 3, Reg8: 2>
==> 00000163: <GetById>: <Reg8: 48, Reg8: 2, UInt8: 11, string_id: 34587>  # String: 'currency' (Identifier)
==> 00000169: <GetById>: <Reg8: 2, Reg8: 2, UInt8: 12, string_id: 41024>  # String: 'setCurrency' (Identifier)
==> 0000016f: <StoreToEnvironment>: <Reg8: 15, UInt8: 10, Reg8: 2>
==> 00000173: <GetByIdShort>: <Reg8: 9, Reg8: 5, UInt8: 1, string_id: 246>  # String: 'useContext' (Identifier)
==> 00000178: <GetByVal>: <Reg8: 2, Reg8: 7, Reg8: 0>
==> 0000017c: <Call2>: <Reg8: 2, Reg8: 6, Reg8: 3, Reg8: 2>
==> 00000181: <GetById>: <Reg8: 2, Reg8: 2, UInt8: 2, string_id: 49787>  # String: 'AuthContext' (Identifier)
==> 00000187: <Call2>: <Reg8: 2, Reg8: 9, Reg8: 3, Reg8: 2>
==> 0000018c: <StoreToEnvironment>: <Reg8: 15, UInt8: 11, Reg8: 2>
==> 00000190: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 1, string_id: 246>  # String: 'useContext' (Identifier)
==> 00000195: <GetByVal>: <Reg8: 0, Reg8: 7, Reg8: 0>
==> 00000199: <Call2>: <Reg8: 0, Reg8: 6, Reg8: 3, Reg8: 0>
==> 0000019e: <GetById>: <Reg8: 0, Reg8: 0, UInt8: 2, string_id: 49787>  # String: 'AuthContext' (Identifier)
==> 000001a4: <Call2>: <Reg8: 0, Reg8: 5, Reg8: 3, Reg8: 0>
==> 000001a9: <GetById>: <Reg8: 5, Reg8: 0, UInt8: 13, string_id: 45654>  # String: 'tokenRef' (Identifier)
==> 000001af: <LoadConstNull>: <Reg8: 19>
==> 000001b1: <Eq>: <Reg8: 6, Reg8: 5, Reg8: 19>
==> 000001b5: <LoadConstUndefined>: <Reg8: 0>
==> 000001b7: <JmpTrue>: <Addr8: 8, Reg8: 6>  # Address: 000001bf
==> 000001ba: <GetByIdShort>: <Reg8: 0, Reg8: 5, UInt8: 14, string_id: 105>  # String: 'current' (Identifier)
==> 000001bf: <StoreToEnvironment>: <Reg8: 15, UInt8: 12, Reg8: 0>
==> 000001c3: <LoadFromEnvironment>: <Reg8: 0, Reg8: 12, UInt8: 5>
==> 000001c7: <GetByIdShort>: <Reg8: 5, Reg8: 0, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 000001cc: <Call2>: <Reg8: 7, Reg8: 5, Reg8: 3, Reg8: 50>
==> 000001d1: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 3>
==> 000001d5: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000001da: <Call3>: <Reg8: 5, Reg8: 5, Reg8: 3, Reg8: 7, Reg8: 11>
==> 000001e0: <GetByVal>: <Reg8: 47, Reg8: 5, Reg8: 50>
==> 000001e4: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 8>
==> 000001e8: <StoreToEnvironment>: <Reg8: 15, UInt8: 13, Reg8: 5>
==> 000001ec: <GetByIdShort>: <Reg8: 5, Reg8: 0, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 000001f1: <LoadConstFalse>: <Reg8: 23>
==> 000001f3: <Call2>: <Reg8: 7, Reg8: 5, Reg8: 3, Reg8: 23>
==> 000001f8: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000001fd: <Call3>: <Reg8: 5, Reg8: 5, Reg8: 3, Reg8: 7, Reg8: 11>
==> 00000203: <GetByVal>: <Reg8: 7, Reg8: 5, Reg8: 50>
==> 00000207: <StoreToEnvironment>: <Reg8: 15, UInt8: 14, Reg8: 7>
==> 0000020b: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 8>
==> 0000020f: <StoreToEnvironment>: <Reg8: 15, UInt8: 15, Reg8: 5>
==> 00000213: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000217: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000021b: <LoadConstUInt8>: <Reg8: 9, UInt8: 20>
==> 0000021e: <GetByVal>: <Reg8: 9, Reg8: 5, Reg8: 9>
==> 00000222: <Call2>: <Reg8: 9, Reg8: 7, Reg8: 3, Reg8: 9>
==> 00000227: <GetById>: <Reg8: 10, Reg8: 9, UInt8: 15, string_id: 52215>  # String: 'createShimmerPlaceholder' (Identifier)
==> 0000022d: <LoadFromEnvironment>: <Reg8: 9, Reg8: 12, UInt8: 9>
==> 00000231: <GetByIdShort>: <Reg8: 9, Reg8: 9, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000236: <Call2>: <Reg8: 33, Reg8: 10, Reg8: 3, Reg8: 9>
==> 0000023b: <GetByIdShort>: <Reg8: 10, Reg8: 0, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000240: <GetById>: <Reg8: 9, Reg8: 10, UInt8: 16, string_id: 41260>  # String: 'createRef' (Identifier)
==> 00000246: <Call1>: <Reg8: 35, Reg8: 9, Reg8: 10>
==> 0000024a: <GetByIdShort>: <Reg8: 10, Reg8: 0, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 0000024f: <LoadConstTrue>: <Reg8: 9>
==> 00000251: <Call2>: <Reg8: 10, Reg8: 10, Reg8: 3, Reg8: 9>
==> 00000256: <GetByIdShort>: <Reg8: 9, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000025b: <Call3>: <Reg8: 10, Reg8: 9, Reg8: 3, Reg8: 10, Reg8: 11>
==> 00000261: <GetByVal>: <Reg8: 9, Reg8: 10, Reg8: 50>
==> 00000265: <StoreToEnvironment>: <Reg8: 15, UInt8: 16, Reg8: 9>
==> 00000269: <GetByVal>: <Reg8: 10, Reg8: 10, Reg8: 8>
==> 0000026d: <StoreToEnvironment>: <Reg8: 15, UInt8: 17, Reg8: 10>
==> 00000271: <GetByIdShort>: <Reg8: 10, Reg8: 0, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 00000276: <Call2>: <Reg8: 13, Reg8: 10, Reg8: 3, Reg8: 30>
==> 0000027b: <GetByIdShort>: <Reg8: 10, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000280: <Call3>: <Reg8: 10, Reg8: 10, Reg8: 3, Reg8: 13, Reg8: 11>
==> 00000286: <GetByVal>: <Reg8: 51, Reg8: 10, Reg8: 50>
==> 0000028a: <StoreToEnvironment>: <Reg8: 15, UInt8: 18, Reg8: 51>
==> 0000028e: <GetByVal>: <Reg8: 10, Reg8: 10, Reg8: 8>
==> 00000292: <StoreToEnvironment>: <Reg8: 15, UInt8: 19, Reg8: 10>
==> 00000296: <LoadConstUInt8>: <Reg8: 10, UInt8: 21>
==> 00000299: <GetByVal>: <Reg8: 10, Reg8: 5, Reg8: 10>
==> 0000029d: <Call2>: <Reg8: 10, Reg8: 7, Reg8: 3, Reg8: 10>
==> 000002a2: <GetById>: <Reg8: 10, Reg8: 10, UInt8: 17, string_id: 49386>  # String: 'useDefaultMap' (Identifier)
==> 000002a8: <Call1>: <Reg8: 10, Reg8: 10, Reg8: 3>
==> 000002ac: <GetById>: <Reg8: 10, Reg8: 10, UInt8: 18, string_id: 46573>  # String: 'setDefaultMap' (Identifier)
==> 000002b2: <StoreToEnvironment>: <Reg8: 15, UInt8: 20, Reg8: 10>
==> 000002b6: <GetByIdShort>: <Reg8: 10, Reg8: 0, UInt8: 9, string_id: 250>  # String: 'useState' (Identifier)
==> 000002bb: <Call1>: <Reg8: 10, Reg8: 10, Reg8: 3>
==> 000002bf: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000002c4: <Call3>: <Reg8: 6, Reg8: 6, Reg8: 3, Reg8: 10, Reg8: 11>
==> 000002ca: <GetByVal>: <Reg8: 10, Reg8: 6, Reg8: 50>
==> 000002ce: <StoreToEnvironment>: <Reg8: 15, UInt8: 21, Reg8: 10>
==> 000002d2: <GetByVal>: <Reg8: 6, Reg8: 6, Reg8: 8>
==> 000002d6: <StoreToEnvironment>: <Reg8: 15, UInt8: 22, Reg8: 6>
==> 000002da: <GetByIdShort>: <Reg8: 6, Reg8: 0, UInt8: 19, string_id: 249>  # String: 'useRef' (Identifier)
==> 000002df: <Call1>: <Reg8: 10, Reg8: 6, Reg8: 3>
==> 000002e3: <StoreToEnvironment>: <Reg8: 15, UInt8: 23, Reg8: 10>
==> 000002e7: <GetByIdShort>: <Reg8: 6, Reg8: 0, UInt8: 19, string_id: 249>  # String: 'useRef' (Identifier)
==> 000002ec: <Call1>: <Reg8: 8, Reg8: 6, Reg8: 3>
==> 000002f0: <StoreToEnvironment>: <Reg8: 15, UInt8: 24, Reg8: 8>
==> 000002f4: <LoadConstString>: <Reg8: 6, string_id: 8611>  # String: 'Setting' (String)
==> 000002f8: <StoreToEnvironment>: <Reg8: 15, UInt8: 25, Reg8: 6>
==> 000002fc: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 6>
==> 00000300: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 20, string_id: 48130>  # String: 'useWindowDimensions' (Identifier)
==> 00000306: <Call1>: <Reg8: 6, Reg8: 6, Reg8: 3>
==> 0000030a: <GetByIdShort>: <Reg8: 36, Reg8: 6, UInt8: 21, string_id: 112>  # String: 'width' (Identifier)
==> 0000030f: <StoreToEnvironment>: <Reg8: 15, UInt8: 26, Reg8: 36>
==> 00000313: <GetByIdShort>: <Reg8: 0, Reg8: 0, UInt8: 19, string_id: 249>  # String: 'useRef' (Identifier)
==> 00000318: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 3>
==> 0000031c: <StoreToEnvironment>: <Reg8: 15, UInt8: 27, Reg8: 0>
==> 00000320: <NewObject>: <Reg8: 0>
==> 00000322: <LoadConstString>: <Reg8: 6, string_id: 36909>  # String: 'manageAccount' (Identifier)
==> 00000326: <Call2>: <Reg8: 6, Reg8: 17, Reg8: 3, Reg8: 6>
==> 0000032b: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 6, string_id: 193>  # String: 'name' (Identifier)
==> 0000032f: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 15>
==> 00000333: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000338: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 22, string_id: 36909>  # String: 'manageAccount' (Identifier)
==> 0000033e: <PutNewOwnById>: <Reg8: 0, Reg8: 6, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000343: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 11>
==> 00000347: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000034c: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 23, string_id: 40709>  # String: 'SETTINGS_ACCOUNT_PREFERENCE' (Identifier)
==> 00000352: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 6, string_id: 152>  # String: 'icon' (Identifier)
==> 00000356: <LoadConstUInt8>: <Reg8: 6, UInt8: 22>
==> 00000359: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 0000035d: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000362: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000367: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000036b: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000036e: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000374
==> 00000371: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000374: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 00000378: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 0000037c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 00000380: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000384: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000389: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000038e: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000392: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000395: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 0000039b
==> 00000398: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 0000039b: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 0000039f: <NewArray>: <Reg8: 20, UInt16: 12>
==> 000003a3: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 0>
==> 000003a7: <NewObject>: <Reg8: 0>
==> 000003a9: <LoadConstString>: <Reg8: 5, string_id: 37267>  # String: 'updatePassword' (Identifier)
==> 000003ad: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 000003b2: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 000003b6: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 000003ba: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000003bf: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 25, string_id: 37267>  # String: 'updatePassword' (Identifier)
==> 000003c5: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 000003ca: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 000003ce: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000003d3: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 26, string_id: 40325>  # String: 'SETTINGS_UPDATE_PASSWORD' (Identifier)
==> 000003d9: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 000003dd: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 000003e1: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 000003e5: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000003e9: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000003ee: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000003f3: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000003f7: <Mov>: <Reg8: 5, Reg8: 1>
==> 000003fa: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000400
==> 000003fd: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000400: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 00000404: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000408: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000040c: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000410: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000415: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000041a: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000041e: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000421: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000427
==> 00000424: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000427: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 0000042b: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 1>
==> 0000042f: <NewObject>: <Reg8: 0>
==> 00000431: <LoadConstString>: <Reg8: 5, string_id: 34672>  # String: 'payment' (Identifier)
==> 00000435: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 0000043a: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 0000043e: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 00000442: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000447: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 27, string_id: 34672>  # String: 'payment' (Identifier)
==> 0000044d: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000452: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 00000456: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000045b: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 28, string_id: 34612>  # String: 'SETTINGS_PAYMENT_INFORMATION' (Identifier)
==> 00000461: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 00000465: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000469: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000046d: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000471: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000476: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000047b: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000047f: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000482: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000488
==> 00000485: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000488: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 0000048c: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000490: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 00000494: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000498: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 0000049d: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000004a2: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000004a6: <Mov>: <Reg8: 5, Reg8: 1>
==> 000004a9: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 000004af
==> 000004ac: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 000004af: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 000004b3: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 2>
==> 000004b7: <NewObject>: <Reg8: 0>
==> 000004b9: <LoadConstString>: <Reg8: 5, string_id: 39046>  # String: 'blinkCard' (Identifier)
==> 000004bd: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 000004c2: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 000004c6: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 000004ca: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000004cf: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 29, string_id: 39046>  # String: 'blinkCard' (Identifier)
==> 000004d5: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 000004da: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 000004de: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000004e3: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 30, string_id: 38784>  # String: 'SETTINGS_BLINK_CARD' (Identifier)
==> 000004e9: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 000004ed: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 000004f1: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 000004f5: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000004f9: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000004fe: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000503: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000507: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000050a: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000510
==> 0000050d: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000510: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 00000514: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000518: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000051c: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000520: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000525: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000052a: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000052e: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000531: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000537
==> 00000534: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000537: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 0000053b: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 7>
==> 0000053f: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000544: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 31, string_id: 40388>  # String: 'IS_BLINK_CARD_ENABLED' (Identifier)
==> 0000054a: <LoadConstString>: <Reg8: 31, string_id: 34601>  # String: 'true' (Identifier)
==> 0000054e: <StrictEq>: <Reg8: 5, Reg8: 5, Reg8: 31>
==> 00000552: <Not>: <Reg8: 5, Reg8: 5>
==> 00000555: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 34762>  # String: 'hide' (Identifier)
==> 0000055a: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 3>
==> 0000055e: <NewObject>: <Reg8: 0>
==> 00000560: <LoadConstString>: <Reg8: 5, string_id: 43219>  # String: 'createBlinkCode' (Identifier)
==> 00000564: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 00000569: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 0000056d: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 00000571: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000576: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 32, string_id: 43219>  # String: 'createBlinkCode' (Identifier)
==> 0000057c: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000581: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 00000585: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000058a: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 33, string_id: 41671>  # String: 'BLINK_CODE_GRAY' (Identifier)
==> 00000590: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 00000594: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000598: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000059c: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000005a0: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000005a5: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000005aa: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000005ae: <Mov>: <Reg8: 5, Reg8: 1>
==> 000005b1: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 000005b7
==> 000005b4: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 000005b7: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 000005bb: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 000005bf: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 000005c3: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000005c7: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000005cc: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000005d1: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000005d5: <Mov>: <Reg8: 5, Reg8: 1>
==> 000005d8: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 000005de
==> 000005db: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 000005de: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 000005e2: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 7>
==> 000005e6: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000005eb: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 34, string_id: 40389>  # String: 'IS_BLINK_CODE_ENABLED' (Identifier)
==> 000005f1: <StrictEq>: <Reg8: 5, Reg8: 5, Reg8: 31>
==> 000005f5: <Not>: <Reg8: 5, Reg8: 5>
==> 000005f8: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 34762>  # String: 'hide' (Identifier)
==> 000005fd: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 4>
==> 00000601: <NewObject>: <Reg8: 0>
==> 00000603: <LoadConstString>: <Reg8: 5, string_id: 46353>  # String: 'membershipAndPrivateAccess' (Identifier)
==> 00000607: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 0000060c: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 00000610: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 00000614: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000619: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 35, string_id: 46353>  # String: 'membershipAndPrivateAccess' (Identifier)
==> 0000061f: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000624: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 00000628: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000062d: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 36, string_id: 35913>  # String: 'SETTINGS_MEMBERSHIP' (Identifier)
==> 00000633: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 00000637: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 0000063b: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000063f: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000643: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000648: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000064d: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000651: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000654: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 0000065a
==> 00000657: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 0000065a: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 0000065e: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000662: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 00000666: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 0000066a: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 0000066f: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000674: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000678: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000067b: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000681
==> 0000067e: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000681: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 00000685: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 7>
==> 00000689: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000068e: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 37, string_id: 40394>  # String: 'IS_MEMBERSHIP_AND_PRIVATE_ACCESS_ENABLED' (Identifier)
==> 00000694: <StrictEq>: <Reg8: 5, Reg8: 5, Reg8: 31>
==> 00000698: <Not>: <Reg8: 5, Reg8: 5>
==> 0000069b: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 34762>  # String: 'hide' (Identifier)
==> 000006a0: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 5>
==> 000006a4: <NewObject>: <Reg8: 0>
==> 000006a6: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 000006aa: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 000006ae: <LoadConstUInt8>: <Reg8: 26, UInt8: 23>
==> 000006b1: <GetByVal>: <Reg8: 11, Reg8: 5, Reg8: 26>
==> 000006b5: <Call2>: <Reg8: 11, Reg8: 7, Reg8: 3, Reg8: 11>
==> 000006ba: <GetByIdShort>: <Reg8: 13, Reg8: 11, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 000006bf: <LoadConstString>: <Reg8: 11, string_id: 38588>  # String: 'privateAccess' (Identifier)
==> 000006c3: <Call2>: <Reg8: 11, Reg8: 17, Reg8: 3, Reg8: 11>
==> 000006c8: <Call2>: <Reg8: 11, Reg8: 13, Reg8: 3, Reg8: 11>
==> 000006cd: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 11, string_id: 193>  # String: 'name' (Identifier)
==> 000006d1: <LoadFromEnvironment>: <Reg8: 11, Reg8: 12, UInt8: 15>
==> 000006d5: <GetByIdShort>: <Reg8: 11, Reg8: 11, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000006da: <GetById>: <Reg8: 11, Reg8: 11, UInt8: 35, string_id: 46353>  # String: 'membershipAndPrivateAccess' (Identifier)
==> 000006e0: <PutNewOwnById>: <Reg8: 0, Reg8: 11, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 000006e5: <LoadFromEnvironment>: <Reg8: 11, Reg8: 12, UInt8: 11>
==> 000006e9: <GetByIdShort>: <Reg8: 11, Reg8: 11, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000006ee: <GetById>: <Reg8: 11, Reg8: 11, UInt8: 36, string_id: 35913>  # String: 'SETTINGS_MEMBERSHIP' (Identifier)
==> 000006f4: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 11, string_id: 152>  # String: 'icon' (Identifier)
==> 000006f8: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000006fc: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000701: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000706: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000070a: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000070d: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000713
==> 00000710: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000713: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 00000717: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 0000071b: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000071f: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000723: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000728: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000072d: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000731: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000734: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 0000073a
==> 00000737: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 0000073a: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 0000073e: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 7>
==> 00000742: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000747: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 39, string_id: 40398>  # String: 'IS_ONLY_PRIVATE_ACCESS_ENABLED' (Identifier)
==> 0000074d: <StrictEq>: <Reg8: 5, Reg8: 5, Reg8: 31>
==> 00000751: <Not>: <Reg8: 5, Reg8: 5>
==> 00000754: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 34762>  # String: 'hide' (Identifier)
==> 00000759: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 6>
==> 0000075d: <NewObject>: <Reg8: 0>
==> 0000075f: <LoadConstString>: <Reg8: 5, string_id: 44462>  # String: 'vehicleInformation' (Identifier)
==> 00000763: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 00000768: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 0000076c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 00000770: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000775: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 40, string_id: 44462>  # String: 'vehicleInformation' (Identifier)
==> 0000077b: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000780: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 00000784: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000789: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 41, string_id: 33547>  # String: 'SETTINGS_VEHICLE_INFORMATION' (Identifier)
==> 0000078f: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 00000793: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000797: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000079b: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 0000079f: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000007a4: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000007a9: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000007ad: <Mov>: <Reg8: 5, Reg8: 1>
==> 000007b0: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 000007b6
==> 000007b3: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 000007b6: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 000007ba: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 000007be: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 000007c2: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 000007c6: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 000007cb: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000007d0: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 000007d4: <Mov>: <Reg8: 5, Reg8: 1>
==> 000007d7: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 000007dd
==> 000007da: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 000007dd: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 000007e1: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 7>
==> 000007e5: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000007ea: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 42, string_id: 40401>  # String: 'IS_VEHICLE_INFO_ENABLED' (Identifier)
==> 000007f0: <StrictEq>: <Reg8: 5, Reg8: 5, Reg8: 31>
==> 000007f4: <Not>: <Reg8: 5, Reg8: 5>
==> 000007f7: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 34762>  # String: 'hide' (Identifier)
==> 000007fc: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 7>
==> 00000800: <NewObject>: <Reg8: 0>
==> 00000802: <LoadConstString>: <Reg8: 5, string_id: 38894>  # String: 'messageCenter' (Identifier)
==> 00000806: <Call2>: <Reg8: 5, Reg8: 17, Reg8: 3, Reg8: 5>
==> 0000080b: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 193>  # String: 'name' (Identifier)
==> 0000080f: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 15>
==> 00000813: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000818: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 43, string_id: 38894>  # String: 'messageCenter' (Identifier)
==> 0000081e: <PutNewOwnById>: <Reg8: 0, Reg8: 5, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 00000823: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 11>
==> 00000827: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000082c: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 44, string_id: 40712>  # String: 'SETTINGS_MESSAGE' (Identifier)
==> 00000832: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 152>  # String: 'icon' (Identifier)
==> 00000836: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 0000083a: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 0000083e: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000842: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 00000847: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000084c: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000850: <Mov>: <Reg8: 5, Reg8: 1>
==> 00000853: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000859
==> 00000856: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000859: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 115>  # String: 'height' (Identifier)
==> 0000085d: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 0>
==> 00000861: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 00000865: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 00000869: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 5>
==> 0000086e: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000873: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000877: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000087a: <JmpFalse>: <Addr8: 6, Reg8: 7>  # Address: 00000880
==> 0000087d: <LoadConstUInt8>: <Reg8: 5, UInt8: 36>
==> 00000880: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 112>  # String: 'width' (Identifier)
==> 00000884: <Not>: <Reg8: 4, Reg8: 4>
==> 00000887: <PutNewOwnById>: <Reg8: 0, Reg8: 4, string_id: 34762>  # String: 'hide' (Identifier)
==> 0000088c: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 8>
==> 00000890: <NewObject>: <Reg8: 0>
==> 00000892: <LoadConstString>: <Reg8: 4, string_id: 39212>  # String: 'notifications' (Identifier)
==> 00000896: <Call2>: <Reg8: 4, Reg8: 17, Reg8: 3, Reg8: 4>
==> 0000089b: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 193>  # String: 'name' (Identifier)
==> 0000089f: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 15>
==> 000008a3: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000008a8: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 45, string_id: 39212>  # String: 'notifications' (Identifier)
==> 000008ae: <PutNewOwnById>: <Reg8: 0, Reg8: 4, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 000008b3: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 11>
==> 000008b7: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000008bc: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 46, string_id: 39527>  # String: 'SETTINGS_NOTIFICATION' (Identifier)
==> 000008c2: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 152>  # String: 'icon' (Identifier)
==> 000008c6: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 000008ca: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 000008ce: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 000008d2: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 000008d7: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000008dc: <Call1>: <Reg8: 5, Reg8: 4, Reg8: 3>
==> 000008e0: <Mov>: <Reg8: 4, Reg8: 1>
==> 000008e3: <JmpFalse>: <Addr8: 6, Reg8: 5>  # Address: 000008e9
==> 000008e6: <LoadConstUInt8>: <Reg8: 4, UInt8: 36>
==> 000008e9: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 115>  # String: 'height' (Identifier)
==> 000008ed: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 000008f1: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 000008f5: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 000008f9: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 000008fe: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000903: <Call1>: <Reg8: 5, Reg8: 4, Reg8: 3>
==> 00000907: <Mov>: <Reg8: 4, Reg8: 1>
==> 0000090a: <JmpFalse>: <Addr8: 6, Reg8: 5>  # Address: 00000910
==> 0000090d: <LoadConstUInt8>: <Reg8: 4, UInt8: 36>
==> 00000910: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 112>  # String: 'width' (Identifier)
==> 00000914: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 9>
==> 00000918: <NewObject>: <Reg8: 0>
==> 0000091a: <LoadConstString>: <Reg8: 4, string_id: 35585>  # String: 'settings' (Identifier)
==> 0000091e: <Call2>: <Reg8: 4, Reg8: 17, Reg8: 3, Reg8: 4>
==> 00000923: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 193>  # String: 'name' (Identifier)
==> 00000927: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 15>
==> 0000092b: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000930: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 47, string_id: 35585>  # String: 'settings' (Identifier)
==> 00000936: <PutNewOwnById>: <Reg8: 0, Reg8: 4, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 0000093b: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 11>
==> 0000093f: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000944: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 48, string_id: 38783>  # String: 'SETTINGS_APP_SETTINGS' (Identifier)
==> 0000094a: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 152>  # String: 'icon' (Identifier)
==> 0000094e: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 00000952: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 00000956: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 0000095a: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 0000095f: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000964: <Call1>: <Reg8: 5, Reg8: 4, Reg8: 3>
==> 00000968: <Mov>: <Reg8: 4, Reg8: 1>
==> 0000096b: <JmpFalse>: <Addr8: 6, Reg8: 5>  # Address: 00000971
==> 0000096e: <LoadConstUInt8>: <Reg8: 4, UInt8: 36>
==> 00000971: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 115>  # String: 'height' (Identifier)
==> 00000975: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 00000979: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 0000097d: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 00000981: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 00000986: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 0000098b: <Call1>: <Reg8: 5, Reg8: 4, Reg8: 3>
==> 0000098f: <Mov>: <Reg8: 4, Reg8: 1>
==> 00000992: <JmpFalse>: <Addr8: 6, Reg8: 5>  # Address: 00000998
==> 00000995: <LoadConstUInt8>: <Reg8: 4, UInt8: 36>
==> 00000998: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 112>  # String: 'width' (Identifier)
==> 0000099c: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 10>
==> 000009a0: <NewObject>: <Reg8: 0>
==> 000009a2: <LoadConstString>: <Reg8: 4, string_id: 35000>  # String: 'legal' (Identifier)
==> 000009a6: <Call2>: <Reg8: 4, Reg8: 17, Reg8: 3, Reg8: 4>
==> 000009ab: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 193>  # String: 'name' (Identifier)
==> 000009af: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 15>
==> 000009b3: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000009b8: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 49, string_id: 35000>  # String: 'legal' (Identifier)
==> 000009be: <PutNewOwnById>: <Reg8: 0, Reg8: 4, string_id: 37301>  # String: 'analyticsName' (Identifier)
==> 000009c3: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 11>
==> 000009c7: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000009cc: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 50, string_id: 40294>  # String: 'SETTINGS_TERMS' (Identifier)
==> 000009d2: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 152>  # String: 'icon' (Identifier)
==> 000009d6: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 000009da: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 000009de: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 000009e2: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 000009e7: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 000009ec: <Call1>: <Reg8: 5, Reg8: 4, Reg8: 3>
==> 000009f0: <Mov>: <Reg8: 4, Reg8: 1>
==> 000009f3: <JmpFalse>: <Addr8: 6, Reg8: 5>  # Address: 000009f9
==> 000009f6: <LoadConstUInt8>: <Reg8: 4, UInt8: 36>
==> 000009f9: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 115>  # String: 'height' (Identifier)
==> 000009fd: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 0>
==> 00000a01: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 1>
==> 00000a05: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 6>
==> 00000a09: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
==> 00000a0e: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 24, string_id: 162>  # String: 'isTablet' (Identifier)
==> 00000a13: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 3>
==> 00000a17: <JmpFalse>: <Addr8: 6, Reg8: 4>  # Address: 00000a1d
==> 00000a1a: <LoadConstUInt8>: <Reg8: 1, UInt8: 36>
==> 00000a1d: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 1, string_id: 112>  # String: 'width' (Identifier)
==> 00000a21: <PutOwnByIndex>: <Reg8: 20, Reg8: 0, UInt8: 11>
==> 00000a25: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 0>
==> 00000a29: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 1>
==> 00000a2d: <LoadConstUInt8>: <Reg8: 1, UInt8: 24>
==> 00000a30: <GetByVal>: <Reg8: 0, Reg8: 5, Reg8: 1>
==> 00000a34: <Call2>: <Reg8: 0, Reg8: 4, Reg8: 3, Reg8: 0>
==> 00000a39: <GetById>: <Reg8: 7, Reg8: 0, UInt8: 51, string_id: 38425>  # String: 'useFocusEffect' (Identifier)
==> 00000a3f: <LoadFromEnvironment>: <Reg8: 0, Reg8: 12, UInt8: 5>
==> 00000a43: <GetByIdShort>: <Reg8: 13, Reg8: 0, UInt8: 52, string_id: 245>  # String: 'useCallback' (Identifier)
==> 00000a48: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 2>
==> 00000a4c: <GetByIdShort>: <Reg8: 11, Reg8: 6, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000a51: <CreateGeneratorClosure>: <Reg8: 6, Reg8: 15, function_id: 29354>  # Function: [#29354  of 9 bytes]: 1 params @ offset 0x0078eeb7
==> 00000a56: <Call2>: <Reg8: 11, Reg8: 11, Reg8: 3, Reg8: 6>
==> 00000a5b: <NewArray>: <Reg8: 6, UInt16: 0>
==> 00000a5f: <Call3>: <Reg8: 6, Reg8: 13, Reg8: 3, Reg8: 11, Reg8: 6>
==> 00000a65: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 3, Reg8: 6>
==> 00000a6a: <GetByIdShort>: <Reg8: 11, Reg8: 0, UInt8: 53, string_id: 247>  # String: 'useEffect' (Identifier)
==> 00000a6f: <CreateClosure>: <Reg8: 7, Reg8: 15, function_id: 29357>  # Function: [#29357  of 15 bytes]: 1 params @ offset 0x0078eeee
==> 00000a74: <NewArray>: <Reg8: 6, UInt16: 0>
==> 00000a78: <Call3>: <Reg8: 6, Reg8: 11, Reg8: 3, Reg8: 7, Reg8: 6>
==> 00000a7e: <GetByVal>: <Reg8: 1, Reg8: 5, Reg8: 1>
==> 00000a82: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 3, Reg8: 1>
==> 00000a87: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 51, string_id: 38425>  # String: 'useFocusEffect' (Identifier)
==> 00000a8d: <GetByIdShort>: <Reg8: 4, Reg8: 0, UInt8: 52, string_id: 245>  # String: 'useCallback' (Identifier)
==> 00000a92: <Eq>: <Reg8: 5, Reg8: 2, Reg8: 19>
==> 00000a96: <LoadConstUndefined>: <Reg8: 0>
==> 00000a98: <JmpTrue>: <Addr8: 9, Reg8: 5>  # Address: 00000aa1
==> 00000a9b: <GetById>: <Reg8: 0, Reg8: 2, UInt8: 54, string_id: 53328>  # String: 'isAuthenticated' (Identifier)
==> 00000aa1: <NewArray>: <Reg8: 2, UInt16: 1>
==> 00000aa5: <PutOwnByIndex>: <Reg8: 2, Reg8: 0, UInt8: 0>
==> 00000aa9: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29358>  # Function: [#29358  of 43 bytes]: 1 params @ offset 0x0078eefd
==> 00000aae: <Call3>: <Reg8: 0, Reg8: 4, Reg8: 3, Reg8: 0, Reg8: 2>
==> 00000ab4: <Call2>: <Reg8: 0, Reg8: 1, Reg8: 3, Reg8: 0>
==> 00000ab9: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29359>  # Function: [#29359  of 37 bytes]: 1 params @ offset 0x0078ef28
==> 00000abe: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 3>
==> 00000ac2: <StoreToEnvironment>: <Reg8: 15, UInt8: 28, Reg8: 0>
==> 00000ac6: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29363>  # Function: [#29363  of 37 bytes]: 1 params @ offset 0x0078f03f
==> 00000acb: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 3>
==> 00000acf: <StoreToEnvironment>: <Reg8: 15, UInt8: 29, Reg8: 0>
==> 00000ad3: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29368>  # Function: [#29368 membershipBalance of 230 bytes]: 2 params @ offset 0x0078f488
==> 00000ad8: <StoreToEnvironment>: <Reg8: 15, UInt8: 30, Reg8: 0>
==> 00000adc: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29369>  # Function: [#29369 getHomeChargerAPI of 112 bytes]: 1 params @ offset 0x0078f56e
==> 00000ae1: <StoreToEnvironment>: <Reg8: 15, UInt8: 31, Reg8: 0>
==> 00000ae5: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29370>  # Function: [#29370 signupNotCompleteInfo of 119 bytes]: 1 params @ offset 0x0078f5de
==> 00000aea: <StoreToEnvironment>: <Reg8: 15, UInt8: 32, Reg8: 0>
==> 00000aee: <CreateClosure>: <Reg8: 21, Reg8: 15, function_id: 29373>  # Function: [#29373 checkIsHQ200enable of 849 bytes]: 1 params @ offset 0x0078f655
==> 00000af3: <StoreToEnvironment>: <Reg8: 15, UInt8: 33, Reg8: 21>
==> 00000af7: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29374>  # Function: [#29374  of 37 bytes]: 1 params @ offset 0x0078f9a6
==> 00000afc: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 3>
==> 00000b00: <StoreToEnvironment>: <Reg8: 15, UInt8: 34, Reg8: 0>
==> 00000b04: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29378>  # Function: [#29378  of 37 bytes]: 1 params @ offset 0x0078fd4f
==> 00000b09: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 3>
==> 00000b0d: <StoreToEnvironment>: <Reg8: 15, UInt8: 35, Reg8: 0>
==> 00000b11: <CreateClosure>: <Reg8: 0, Reg8: 15, function_id: 29382>  # Function: [#29382 generateBlinkCode of 98 bytes]: 1 params @ offset 0x0078ff1e
==> 00000b16: <StoreToEnvironment>: <Reg8: 15, UInt8: 36, Reg8: 0>
==> 00000b1a: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 17>
==> 00000b1e: <GetByIdShort>: <Reg8: 2, Reg8: 5, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000b23: <LoadFromEnvironment>: <Reg8: 4, Reg8: 12, UInt8: 6>
==> 00000b27: <GetByIdShort>: <Reg8: 1, Reg8: 4, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000b2c: <NewObject>: <Reg8: 0>
==> 00000b2e: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000b32: <LoadFromEnvironment>: <Reg8: 7, Reg8: 12, UInt8: 16>
==> 00000b36: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000b3b: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 57, string_id: 117>  # String: 'container' (Identifier)
==> 00000b40: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 6, string_id: 116>  # String: 'style' (Identifier)
==> 00000b44: <GetByIdShort>: <Reg8: 6, Reg8: 5, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000b49: <GetByIdShort>: <Reg8: 5, Reg8: 4, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000b4e: <NewObject>: <Reg8: 4>
==> 00000b50: <GetByIdShort>: <Reg8: 7, Reg8: 7, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000b55: <GetById>: <Reg8: 7, Reg8: 7, UInt8: 58, string_id: 45746>  # String: 'shadowVW' (Identifier)
==> 00000b5b: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 116>  # String: 'style' (Identifier)
==> 00000b5f: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000b63: <LoadFromEnvironment>: <Reg8: 28, Reg8: 12, UInt8: 17>
==> 00000b67: <GetByIdShort>: <Reg8: 13, Reg8: 28, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000b6c: <LoadFromEnvironment>: <Reg8: 24, Reg8: 12, UInt8: 6>
==> 00000b70: <GetByIdShort>: <Reg8: 11, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000b75: <NewObject>: <Reg8: 7>
==> 00000b77: <JmpTrueLong>: <Addr32: 1015, Reg8: 9>  # Address: 00000f6e
==> 00000b7d: <LoadFromEnvironment>: <Reg8: 18, Reg8: 12, UInt8: 16>
==> 00000b81: <GetByIdShort>: <Reg8: 9, Reg8: 18, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000b86: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 60, string_id: 44542>  # String: 'subContainer' (Identifier)
==> 00000b8c: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 9, string_id: 116>  # String: 'style' (Identifier)
==> 00000b90: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000b94: <GetByIdShort>: <Reg8: 16, Reg8: 28, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000b99: <GetByIdShort>: <Reg8: 14, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000b9e: <NewObject>: <Reg8: 9>
==> 00000ba0: <GetByIdShort>: <Reg8: 18, Reg8: 18, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000ba5: <GetById>: <Reg8: 18, Reg8: 18, UInt8: 61, string_id: 48683>  # String: 'outerView' (Identifier)
==> 00000bab: <PutNewOwnByIdShort>: <Reg8: 9, Reg8: 18, string_id: 116>  # String: 'style' (Identifier)
==> 00000baf: <PutNewOwnByIdShort>: <Reg8: 9, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000bb3: <GetByIdShort>: <Reg8: 25, Reg8: 28, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000bb8: <GetByIdShort>: <Reg8: 22, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000bbd: <NewObject>: <Reg8: 18>
==> 00000bbf: <Mov>: <Reg8: 27, Reg8: 40>
==> 00000bc2: <JmpTrue>: <Addr8: 6, Reg8: 27>  # Address: 00000bc8
==> 00000bc5: <Mov>: <Reg8: 27, Reg8: 43>
==> 00000bc8: <JmpFalse>: <Addr8: 18, Reg8: 27>  # Address: 00000bda
==> 00000bcb: <LoadFromEnvironment>: <Reg8: 29, Reg8: 12, UInt8: 16>
==> 00000bcf: <GetByIdShort>: <Reg8: 29, Reg8: 29, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000bd4: <GetById>: <Reg8: 27, Reg8: 29, UInt8: 62, string_id: 41646>  # String: 'outerAvatarCircle' (Identifier)
==> 00000bda: <PutNewOwnByIdShort>: <Reg8: 18, Reg8: 27, string_id: 116>  # String: 'style' (Identifier)
==> 00000bde: <LoadFromEnvironment>: <Reg8: 27, Reg8: 12, UInt8: 17>
==> 00000be2: <GetByIdShort>: <Reg8: 34, Reg8: 27, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000be7: <JmpTrueLong>: <Addr32: 142, Reg8: 40>  # Address: 00000c75
==> 00000bed: <JmpTrue>: <Addr8: 18, Reg8: 43>  # Address: 00000bff
==> 00000bf0: <GetByIdShort>: <Reg8: 29, Reg8: 27, UInt8: 63, string_id: 22>  # String: 'Fragment' (Identifier)
==> 00000bf5: <NewObject>: <Reg8: 27>
==> 00000bf7: <Call3>: <Reg8: 27, Reg8: 34, Reg8: 3, Reg8: 29, Reg8: 27>
==> 00000bfd: <Jmp>: <Addr8: 118>  # Address: 00000c73
==> 00000bff: <LoadFromEnvironment>: <Reg8: 29, Reg8: 12, UInt8: 6>
==> 00000c03: <GetByIdShort>: <Reg8: 32, Reg8: 29, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000c08: <NewObject>: <Reg8: 29>
==> 00000c0a: <Mov>: <Reg8: 37, Reg8: 43>
==> 00000c0d: <JmpFalse>: <Addr8: 18, Reg8: 37>  # Address: 00000c1f
==> 00000c10: <LoadFromEnvironment>: <Reg8: 41, Reg8: 12, UInt8: 16>
==> 00000c14: <GetByIdShort>: <Reg8: 41, Reg8: 41, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000c19: <GetById>: <Reg8: 37, Reg8: 41, UInt8: 64, string_id: 54371>  # String: 'userIcon' (Identifier)
==> 00000c1f: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 37, string_id: 116>  # String: 'style' (Identifier)
==> 00000c23: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000c27: <LoadFromEnvironment>: <Reg8: 37, Reg8: 12, UInt8: 17>
==> 00000c2b: <GetByIdShort>: <Reg8: 42, Reg8: 37, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000c30: <LoadFromEnvironment>: <Reg8: 37, Reg8: 12, UInt8: 6>
==> 00000c34: <GetByIdShort>: <Reg8: 41, Reg8: 37, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00000c39: <NewObject>: <Reg8: 37>
==> 00000c3b: <GetGlobalObject>: <Reg8: 44>
==> 00000c3d: <TryGetById>: <Reg8: 44, Reg8: 44, UInt8: 66, string_id: 40>  # String: 'String' (Identifier)
==> 00000c43: <Call2>: <Reg8: 44, Reg8: 44, Reg8: 3, Reg8: 43>
==> 00000c48: <PutNewOwnByIdShort>: <Reg8: 37, Reg8: 44, string_id: 234>  # String: 'testID' (Identifier)
==> 00000c4c: <LoadFromEnvironment>: <Reg8: 44, Reg8: 12, UInt8: 16>
==> 00000c50: <GetByIdShort>: <Reg8: 44, Reg8: 44, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000c55: <GetById>: <Reg8: 44, Reg8: 44, UInt8: 67, string_id: 50223>  # String: 'userProfileAvatar' (Identifier)
==> 00000c5b: <PutNewOwnByIdShort>: <Reg8: 37, Reg8: 44, string_id: 116>  # String: 'style' (Identifier)
==> 00000c5f: <PutNewOwnByIdShort>: <Reg8: 37, Reg8: 43, string_id: 98>  # String: 'children' (Identifier)
==> 00000c63: <Call3>: <Reg8: 37, Reg8: 42, Reg8: 3, Reg8: 41, Reg8: 37>
==> 00000c69: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 37, string_id: 98>  # String: 'children' (Identifier)
==> 00000c6d: <Call3>: <Reg8: 27, Reg8: 34, Reg8: 3, Reg8: 32, Reg8: 29>
==> 00000c73: <Jmp>: <Addr8: 66>  # Address: 00000cb5
==> 00000c75: <LoadFromEnvironment>: <Reg8: 29, Reg8: 12, UInt8: 6>
==> 00000c79: <GetById>: <Reg8: 32, Reg8: 29, UInt8: 68, string_id: 37081>  # String: 'Image' (Identifier)
==> 00000c7f: <NewObjectWithBufferLong>: <Reg8: 29, UInt16: 5, UInt16: 5, UInt32: 42168, UInt32: 85570>  # Object: {'accessibilityLabel': 'Setting ICON_SETTING_USER', 'style': null, 'source': null, 'accessible': false, 'testID': 'Setting ICON_SETTING_USER'}
==> 00000c8d: <LoadFromEnvironment>: <Reg8: 37, Reg8: 12, UInt8: 16>
==> 00000c91: <GetByIdShort>: <Reg8: 37, Reg8: 37, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000c96: <GetById>: <Reg8: 37, Reg8: 37, UInt8: 69, string_id: 38885>  # String: 'avartarStyles' (Identifier)
==> 00000c9c: <PutById>: <Reg8: 29, Reg8: 37, UInt8: 1, string_id: 116>  # String: 'style' (Identifier)
==> 00000ca2: <NewObject>: <Reg8: 37>
==> 00000ca4: <PutNewOwnById>: <Reg8: 37, Reg8: 40, string_id: 33769>  # String: 'uri' (Identifier)
==> 00000ca9: <PutById>: <Reg8: 29, Reg8: 37, UInt8: 2, string_id: 54>  # String: 'source' (Identifier)
==> 00000caf: <Call3>: <Reg8: 27, Reg8: 34, Reg8: 3, Reg8: 32, Reg8: 29>
==> 00000cb5: <PutNewOwnByIdShort>: <Reg8: 18, Reg8: 27, string_id: 98>  # String: 'children' (Identifier)
==> 00000cb9: <Call3>: <Reg8: 22, Reg8: 25, Reg8: 3, Reg8: 22, Reg8: 18>
==> 00000cbf: <NewArray>: <Reg8: 18, UInt16: 2>
==> 00000cc3: <PutOwnByIndex>: <Reg8: 18, Reg8: 22, UInt8: 0>
==> 00000cc7: <LoadFromEnvironment>: <Reg8: 32, Reg8: 12, UInt8: 17>
==> 00000ccb: <GetByIdShort>: <Reg8: 27, Reg8: 32, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000cd0: <LoadFromEnvironment>: <Reg8: 29, Reg8: 12, UInt8: 6>
==> 00000cd4: <GetByIdShort>: <Reg8: 25, Reg8: 29, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000cd9: <NewObject>: <Reg8: 22>
==> 00000cdb: <LoadFromEnvironment>: <Reg8: 37, Reg8: 12, UInt8: 16>
==> 00000cdf: <GetByIdShort>: <Reg8: 34, Reg8: 37, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000ce4: <GetById>: <Reg8: 40, Reg8: 34, UInt8: 70, string_id: 34081>  # String: 'marginLeft10' (Identifier)
==> 00000cea: <NewArray>: <Reg8: 34, UInt16: 2>
==> 00000cee: <PutOwnByIndex>: <Reg8: 34, Reg8: 40, UInt8: 0>
==> 00000cf2: <NewObject>: <Reg8: 40>
==> 00000cf4: <LoadConstDouble>: <Reg8: 41, Double: 0.6>
==> 00000cfe: <Mul>: <Reg8: 41, Reg8: 36, Reg8: 41>
==> 00000d02: <PutNewOwnById>: <Reg8: 40, Reg8: 41, string_id: 48613>  # String: 'maxWidth' (Identifier)
==> 00000d07: <PutOwnByIndex>: <Reg8: 34, Reg8: 40, UInt8: 1>
==> 00000d0b: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 34, string_id: 116>  # String: 'style' (Identifier)
==> 00000d0f: <GetByIdShort>: <Reg8: 34, Reg8: 32, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000d14: <GetByIdShort>: <Reg8: 32, Reg8: 29, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00000d19: <NewObjectWithBuffer>: <Reg8: 29, UInt16: 7, UInt16: 5, UInt16: 42174, UInt16: 62053>  # Object: {'numberOfLines': 1, 'ellipsizeMode': 'tail', 'accessible': false, 'testID': null, 'accessibilityLabel': 'Setting Username'}
==> 00000d23: <GetGlobalObject>: <Reg8: 46>
==> 00000d25: <TryGetById>: <Reg8: 41, Reg8: 46, UInt8: 66, string_id: 40>  # String: 'String' (Identifier)
==> 00000d2b: <LoadConstString>: <Reg8: 45, string_id: 33666>  # String: ' ' (Identifier)
==> 00000d2f: <Add>: <Reg8: 40, Reg8: 39, Reg8: 45>
==> 00000d33: <Add>: <Reg8: 40, Reg8: 40, Reg8: 38>
==> 00000d37: <Call2>: <Reg8: 40, Reg8: 41, Reg8: 3, Reg8: 40>
==> 00000d3c: <PutById>: <Reg8: 29, Reg8: 40, UInt8: 3, string_id: 234>  # String: 'testID' (Identifier)
==> 00000d42: <GetByIdShort>: <Reg8: 37, Reg8: 37, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000d47: <GetById>: <Reg8: 40, Reg8: 37, UInt8: 71, string_id: 38533>  # String: 'containerHeading' (Identifier)
==> 00000d4d: <NewArray>: <Reg8: 37, UInt16: 1>
==> 00000d51: <PutOwnByIndex>: <Reg8: 37, Reg8: 40, UInt8: 0>
==> 00000d55: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 37, string_id: 116>  # String: 'style' (Identifier)
==> 00000d59: <NewArray>: <Reg8: 37, UInt16: 3>
==> 00000d5d: <PutOwnByIndex>: <Reg8: 37, Reg8: 39, UInt8: 0>
==> 00000d61: <PutOwnByIndex>: <Reg8: 37, Reg8: 45, UInt8: 1>
==> 00000d65: <PutOwnByIndex>: <Reg8: 37, Reg8: 38, UInt8: 2>
==> 00000d69: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 37, string_id: 98>  # String: 'children' (Identifier)
==> 00000d6d: <Call3>: <Reg8: 32, Reg8: 34, Reg8: 3, Reg8: 32, Reg8: 29>
==> 00000d73: <NewArray>: <Reg8: 29, UInt16: 2>
==> 00000d77: <PutOwnByIndex>: <Reg8: 29, Reg8: 32, UInt8: 0>
==> 00000d7b: <LoadFromEnvironment>: <Reg8: 32, Reg8: 12, UInt8: 7>
==> 00000d7f: <GetByIdShort>: <Reg8: 32, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000d84: <GetById>: <Reg8: 32, Reg8: 32, UInt8: 72, string_id: 40359>  # String: 'IS_ACCOUNT_BAL_ENABLED' (Identifier)
==> 00000d8a: <StrictEq>: <Reg8: 32, Reg8: 32, Reg8: 31>
==> 00000d8e: <JmpFalseLong>: <Addr32: 437, Reg8: 32>  # Address: 00000f43
==> 00000d94: <LoadFromEnvironment>: <Reg8: 44, Reg8: 12, UInt8: 17>
==> 00000d98: <GetByIdShort>: <Reg8: 38, Reg8: 44, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000d9d: <LoadFromEnvironment>: <Reg8: 43, Reg8: 12, UInt8: 6>
==> 00000da1: <GetByIdShort>: <Reg8: 37, Reg8: 43, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000da6: <NewObject>: <Reg8: 34>
==> 00000da8: <LoadFromEnvironment>: <Reg8: 42, Reg8: 12, UInt8: 16>
==> 00000dac: <GetByIdShort>: <Reg8: 39, Reg8: 42, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000db1: <GetById>: <Reg8: 40, Reg8: 39, UInt8: 73, string_id: 54028>  # String: 'priceViewText' (Identifier)
==> 00000db7: <NewArray>: <Reg8: 39, UInt16: 2>
==> 00000dbb: <PutOwnByIndex>: <Reg8: 39, Reg8: 40, UInt8: 0>
==> 00000dbf: <NewObject>: <Reg8: 40>
==> 00000dc1: <LoadFromEnvironment>: <Reg8: 49, Reg8: 12, UInt8: 0>
==> 00000dc5: <LoadFromEnvironment>: <Reg8: 41, Reg8: 12, UInt8: 1>
==> 00000dc9: <GetByVal>: <Reg8: 41, Reg8: 41, Reg8: 26>
==> 00000dcd: <Call2>: <Reg8: 41, Reg8: 49, Reg8: 3, Reg8: 41>
==> 00000dd2: <GetById>: <Reg8: 49, Reg8: 41, UInt8: 74, string_id: 54176>  # String: 'upperCase' (Identifier)
==> 00000dd8: <Eq>: <Reg8: 52, Reg8: 51, Reg8: 19>
==> 00000ddc: <LoadConstUndefined>: <Reg8: 41>
==> 00000dde: <JmpTrue>: <Addr8: 9, Reg8: 52>  # Address: 00000de7
==> 00000de1: <GetById>: <Reg8: 41, Reg8: 51, UInt8: 75, string_id: 47458>  # String: 'membershipPlan' (Identifier)
==> 00000de7: <Call2>: <Reg8: 49, Reg8: 49, Reg8: 3, Reg8: 41>
==> 00000dec: <LoadFromEnvironment>: <Reg8: 52, Reg8: 12, UInt8: 0>
==> 00000df0: <LoadFromEnvironment>: <Reg8: 53, Reg8: 12, UInt8: 1>
==> 00000df4: <LoadConstUInt8>: <Reg8: 41, UInt8: 28>
==> 00000df7: <GetByVal>: <Reg8: 41, Reg8: 53, Reg8: 41>
==> 00000dfb: <Call2>: <Reg8: 41, Reg8: 52, Reg8: 3, Reg8: 41>
==> 00000e00: <GetById>: <Reg8: 41, Reg8: 41, UInt8: 76, string_id: 45423>  # String: 'membershipStatus' (Identifier)
==> 00000e06: <GetById>: <Reg8: 41, Reg8: 41, UInt8: 77, string_id: 35768>  # String: 'PLUS' (Identifier)
==> 00000e0c: <JStrictEqual>: <Addr8: 46, Reg8: 49, Reg8: 41>  # Address: 00000e3a
==> 00000e10: <Eq>: <Reg8: 49, Reg8: 51, Reg8: 19>
==> 00000e14: <LoadConstUndefined>: <Reg8: 41>
==> 00000e16: <JmpTrue>: <Addr8: 9, Reg8: 49>  # Address: 00000e1f
==> 00000e19: <GetById>: <Reg8: 41, Reg8: 51, UInt8: 78, string_id: 37036>  # String: 'blinkCash' (Identifier)
==> 00000e1f: <JLess>: <Addr8: 15, Reg8: 41, Reg8: 50>  # Address: 00000e2e
==> 00000e23: <LoadFromEnvironment>: <Reg8: 41, Reg8: 12, UInt8: 10>
==> 00000e27: <GetByIdShort>: <Reg8: 41, Reg8: 41, UInt8: 79, string_id: 10>  # String: 'BLACK' (Identifier)
==> 00000e2c: <Jmp>: <Addr8: 54>  # Address: 00000e62
==> 00000e2e: <LoadFromEnvironment>: <Reg8: 49, Reg8: 12, UInt8: 10>
==> 00000e32: <GetById>: <Reg8: 41, Reg8: 49, UInt8: 80, string_id: 42127>  # String: 'RED_balance' (Identifier)
==> 00000e38: <Jmp>: <Addr8: 42>  # Address: 00000e62
==> 00000e3a: <Eq>: <Reg8: 52, Reg8: 51, Reg8: 19>
==> 00000e3e: <LoadConstUndefined>: <Reg8: 49>
==> 00000e40: <JmpTrue>: <Addr8: 9, Reg8: 52>  # Address: 00000e49
==> 00000e43: <GetById>: <Reg8: 49, Reg8: 51, UInt8: 81, string_id: 39430>  # String: 'chargeBalance' (Identifier)
==> 00000e49: <JLessEqual>: <Addr8: 16, Reg8: 49, Reg8: 50>  # Address: 00000e59
==> 00000e4d: <LoadFromEnvironment>: <Reg8: 49, Reg8: 12, UInt8: 10>
==> 00000e51: <GetById>: <Reg8: 41, Reg8: 49, UInt8: 80, string_id: 42127>  # String: 'RED_balance' (Identifier)
==> 00000e57: <Jmp>: <Addr8: 11>  # Address: 00000e62
==> 00000e59: <LoadFromEnvironment>: <Reg8: 49, Reg8: 12, UInt8: 10>
==> 00000e5d: <GetByIdShort>: <Reg8: 41, Reg8: 49, UInt8: 79, string_id: 10>  # String: 'BLACK' (Identifier)
==> 00000e62: <PutNewOwnByIdShort>: <Reg8: 40, Reg8: 41, string_id: 81>  # String: 'backgroundColor' (Identifier)
==> 00000e66: <PutOwnByIndex>: <Reg8: 39, Reg8: 40, UInt8: 1>
==> 00000e6a: <PutNewOwnByIdShort>: <Reg8: 34, Reg8: 39, string_id: 116>  # String: 'style' (Identifier)
==> 00000e6e: <GetByIdShort>: <Reg8: 41, Reg8: 44, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000e73: <GetByIdShort>: <Reg8: 40, Reg8: 43, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00000e78: <NewObjectWithBufferLong>: <Reg8: 39, UInt16: 5, UInt16: 4, UInt32: 42195, UInt32: 85650>  # Object: {'style': null, 'testID': 'Account balance', 'accessible': false, 'accessibilityLabel': 'setting Balance'}
==> 00000e86: <GetByIdShort>: <Reg8: 42, Reg8: 42, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000e8b: <GetById>: <Reg8: 49, Reg8: 42, UInt8: 82, string_id: 54025>  # String: 'priceText' (Identifier)
==> 00000e91: <NewArray>: <Reg8: 42, UInt16: 1>
==> 00000e95: <PutOwnByIndex>: <Reg8: 42, Reg8: 49, UInt8: 0>
==> 00000e99: <PutById>: <Reg8: 39, Reg8: 42, UInt8: 1, string_id: 116>  # String: 'style' (Identifier)
==> 00000e9f: <LoadFromEnvironment>: <Reg8: 49, Reg8: 12, UInt8: 0>
==> 00000ea3: <LoadFromEnvironment>: <Reg8: 50, Reg8: 12, UInt8: 1>
==> 00000ea7: <GetByVal>: <Reg8: 42, Reg8: 50, Reg8: 26>
==> 00000eab: <Call2>: <Reg8: 42, Reg8: 49, Reg8: 3, Reg8: 42>
==> 00000eb0: <GetByIdShort>: <Reg8: 51, Reg8: 42, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 00000eb5: <LoadConstString>: <Reg8: 42, string_id: 43991>  # String: 'accountBalance' (Identifier)
==> 00000eb9: <Call2>: <Reg8: 42, Reg8: 17, Reg8: 3, Reg8: 42>
==> 00000ebe: <Call2>: <Reg8: 51, Reg8: 51, Reg8: 3, Reg8: 42>
==> 00000ec3: <NewArray>: <Reg8: 42, UInt16: 4>
==> 00000ec7: <PutOwnByIndex>: <Reg8: 42, Reg8: 51, UInt8: 0>
==> 00000ecb: <LoadConstString>: <Reg8: 51, string_id: 33675>  # String: ':' (Identifier)
==> 00000ecf: <PutOwnByIndex>: <Reg8: 42, Reg8: 51, UInt8: 1>
==> 00000ed3: <PutOwnByIndex>: <Reg8: 42, Reg8: 45, UInt8: 2>
==> 00000ed7: <GetByIdShort>: <Reg8: 45, Reg8: 44, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000edc: <GetByIdShort>: <Reg8: 44, Reg8: 43, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00000ee1: <NewObject>: <Reg8: 43>
==> 00000ee3: <TryGetById>: <Reg8: 52, Reg8: 46, UInt8: 66, string_id: 40>  # String: 'String' (Identifier)
==> 00000ee9: <LoadConstUInt8>: <Reg8: 46, UInt8: 32>
==> 00000eec: <GetByVal>: <Reg8: 51, Reg8: 50, Reg8: 46>
==> 00000ef0: <Call2>: <Reg8: 51, Reg8: 49, Reg8: 3, Reg8: 51>
==> 00000ef5: <GetById>: <Reg8: 51, Reg8: 51, UInt8: 83, string_id: 33372>  # String: 'amountWithCurrency' (Identifier)
==> 00000efb: <Call4>: <Reg8: 51, Reg8: 51, Reg8: 3, Reg8: 47, Reg8: 48, Reg8: 23>
==> 00000f02: <Call2>: <Reg8: 51, Reg8: 52, Reg8: 3, Reg8: 51>
==> 00000f07: <PutNewOwnByIdShort>: <Reg8: 43, Reg8: 51, string_id: 234>  # String: 'testID' (Identifier)
==> 00000f0b: <GetByVal>: <Reg8: 46, Reg8: 50, Reg8: 46>
==> 00000f0f: <Call2>: <Reg8: 46, Reg8: 49, Reg8: 3, Reg8: 46>
==> 00000f14: <GetById>: <Reg8: 46, Reg8: 46, UInt8: 83, string_id: 33372>  # String: 'amountWithCurrency' (Identifier)
==> 00000f1a: <Call4>: <Reg8: 46, Reg8: 46, Reg8: 3, Reg8: 47, Reg8: 48, Reg8: 23>
==> 00000f21: <PutNewOwnByIdShort>: <Reg8: 43, Reg8: 46, string_id: 98>  # String: 'children' (Identifier)
==> 00000f25: <Call3>: <Reg8: 43, Reg8: 45, Reg8: 3, Reg8: 44, Reg8: 43>
==> 00000f2b: <PutOwnByIndex>: <Reg8: 42, Reg8: 43, UInt8: 3>
==> 00000f2f: <PutNewOwnByIdShort>: <Reg8: 39, Reg8: 42, string_id: 98>  # String: 'children' (Identifier)
==> 00000f33: <Call3>: <Reg8: 39, Reg8: 41, Reg8: 3, Reg8: 40, Reg8: 39>
==> 00000f39: <PutNewOwnByIdShort>: <Reg8: 34, Reg8: 39, string_id: 98>  # String: 'children' (Identifier)
==> 00000f3d: <Call3>: <Reg8: 32, Reg8: 38, Reg8: 3, Reg8: 37, Reg8: 34>
==> 00000f43: <PutOwnByIndex>: <Reg8: 29, Reg8: 32, UInt8: 1>
==> 00000f47: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 29, string_id: 98>  # String: 'children' (Identifier)
==> 00000f4b: <Call3>: <Reg8: 22, Reg8: 27, Reg8: 3, Reg8: 25, Reg8: 22>
==> 00000f51: <PutOwnByIndex>: <Reg8: 18, Reg8: 22, UInt8: 1>
==> 00000f55: <PutNewOwnByIdShort>: <Reg8: 9, Reg8: 18, string_id: 98>  # String: 'children' (Identifier)
==> 00000f59: <Call3>: <Reg8: 9, Reg8: 16, Reg8: 3, Reg8: 14, Reg8: 9>
==> 00000f5f: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 9, string_id: 98>  # String: 'children' (Identifier)
==> 00000f63: <Call3>: <Reg8: 9, Reg8: 13, Reg8: 3, Reg8: 11, Reg8: 7>
==> 00000f69: <JmpLong>: <Addr32: 333>  # Address: 000010b6
==> 00000f6e: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000f72: <LoadFromEnvironment>: <Reg8: 32, Reg8: 12, UInt8: 16>
==> 00000f76: <GetByIdShort>: <Reg8: 14, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000f7b: <GetById>: <Reg8: 14, Reg8: 14, UInt8: 60, string_id: 44542>  # String: 'subContainer' (Identifier)
==> 00000f81: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 14, string_id: 116>  # String: 'style' (Identifier)
==> 00000f85: <GetByIdShort>: <Reg8: 18, Reg8: 28, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000f8a: <GetByIdShort>: <Reg8: 16, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000f8f: <NewObject>: <Reg8: 14>
==> 00000f91: <GetByIdShort>: <Reg8: 22, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000f96: <GetById>: <Reg8: 22, Reg8: 22, UInt8: 61, string_id: 48683>  # String: 'outerView' (Identifier)
==> 00000f9c: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 22, string_id: 116>  # String: 'style' (Identifier)
==> 00000fa0: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000fa4: <GetByIdShort>: <Reg8: 27, Reg8: 28, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000fa9: <GetByIdShort>: <Reg8: 25, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00000fae: <NewObject>: <Reg8: 22>
==> 00000fb0: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00000fb4: <GetByIdShort>: <Reg8: 29, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000fb9: <GetById>: <Reg8: 29, Reg8: 29, UInt8: 84, string_id: 45747>  # String: 'userIconMainVW' (Identifier)
==> 00000fbf: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 29, string_id: 116>  # String: 'style' (Identifier)
==> 00000fc3: <GetByIdShort>: <Reg8: 34, Reg8: 28, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000fc8: <NewObject>: <Reg8: 29>
==> 00000fca: <GetByIdShort>: <Reg8: 37, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00000fcf: <GetById>: <Reg8: 37, Reg8: 37, UInt8: 64, string_id: 54371>  # String: 'userIcon' (Identifier)
==> 00000fd5: <PutNewOwnById>: <Reg8: 29, Reg8: 37, string_id: 44789>  # String: 'shimmerStyle' (Identifier)
==> 00000fda: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 35, string_id: 123>  # String: 'ref' (Identifier)
==> 00000fde: <Call3>: <Reg8: 29, Reg8: 34, Reg8: 3, Reg8: 33, Reg8: 29>
==> 00000fe4: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 29, string_id: 98>  # String: 'children' (Identifier)
==> 00000fe8: <Call3>: <Reg8: 25, Reg8: 27, Reg8: 3, Reg8: 25, Reg8: 22>
==> 00000fee: <NewArray>: <Reg8: 22, UInt16: 2>
==> 00000ff2: <PutOwnByIndex>: <Reg8: 22, Reg8: 25, UInt8: 0>
==> 00000ff6: <GetByIdShort>: <Reg8: 27, Reg8: 28, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 00000ffb: <GetByIdShort>: <Reg8: 25, Reg8: 24, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00001000: <NewObject>: <Reg8: 24>
==> 00001002: <GetByIdShort>: <Reg8: 29, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001007: <GetById>: <Reg8: 34, Reg8: 29, UInt8: 70, string_id: 34081>  # String: 'marginLeft10' (Identifier)
==> 0000100d: <NewArray>: <Reg8: 29, UInt16: 2>
==> 00001011: <PutOwnByIndex>: <Reg8: 29, Reg8: 34, UInt8: 0>
==> 00001015: <NewObject>: <Reg8: 34>
==> 00001017: <LoadConstDouble>: <Reg8: 35, Double: 0.6>
==> 00001021: <Mul>: <Reg8: 35, Reg8: 36, Reg8: 35>
==> 00001025: <PutNewOwnById>: <Reg8: 34, Reg8: 35, string_id: 48613>  # String: 'maxWidth' (Identifier)
==> 0000102a: <PutOwnByIndex>: <Reg8: 29, Reg8: 34, UInt8: 1>
==> 0000102e: <PutNewOwnByIdShort>: <Reg8: 24, Reg8: 29, string_id: 116>  # String: 'style' (Identifier)
==> 00001032: <GetByIdShort>: <Reg8: 29, Reg8: 28, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001037: <NewObject>: <Reg8: 28>
==> 00001039: <GetByIdShort>: <Reg8: 32, Reg8: 32, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000103e: <GetById>: <Reg8: 32, Reg8: 32, UInt8: 85, string_id: 45760>  # String: 'namePlaceholderShimmer' (Identifier)
==> 00001044: <PutNewOwnByIdShort>: <Reg8: 28, Reg8: 32, string_id: 116>  # String: 'style' (Identifier)
==> 00001048: <Call3>: <Reg8: 29, Reg8: 29, Reg8: 3, Reg8: 33, Reg8: 28>
==> 0000104e: <NewArray>: <Reg8: 28, UInt16: 2>
==> 00001052: <PutOwnByIndex>: <Reg8: 28, Reg8: 29, UInt8: 0>
==> 00001056: <LoadFromEnvironment>: <Reg8: 29, Reg8: 12, UInt8: 7>
==> 0000105a: <GetByIdShort>: <Reg8: 29, Reg8: 29, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000105f: <GetById>: <Reg8: 29, Reg8: 29, UInt8: 72, string_id: 40359>  # String: 'IS_ACCOUNT_BAL_ENABLED' (Identifier)
==> 00001065: <StrictEq>: <Reg8: 29, Reg8: 29, Reg8: 31>
==> 00001069: <JmpFalse>: <Addr8: 39, Reg8: 29>  # Address: 00001090
==> 0000106c: <LoadFromEnvironment>: <Reg8: 31, Reg8: 12, UInt8: 17>
==> 00001070: <GetByIdShort>: <Reg8: 32, Reg8: 31, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001075: <NewObject>: <Reg8: 31>
==> 00001077: <LoadFromEnvironment>: <Reg8: 34, Reg8: 12, UInt8: 16>
==> 0000107b: <GetByIdShort>: <Reg8: 34, Reg8: 34, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001080: <GetById>: <Reg8: 34, Reg8: 34, UInt8: 86, string_id: 42128>  # String: 'balancePlaceholderShimmer' (Identifier)
==> 00001086: <PutNewOwnByIdShort>: <Reg8: 31, Reg8: 34, string_id: 116>  # String: 'style' (Identifier)
==> 0000108a: <Call3>: <Reg8: 29, Reg8: 32, Reg8: 3, Reg8: 33, Reg8: 31>
==> 00001090: <PutOwnByIndex>: <Reg8: 28, Reg8: 29, UInt8: 1>
==> 00001094: <PutNewOwnByIdShort>: <Reg8: 24, Reg8: 28, string_id: 98>  # String: 'children' (Identifier)
==> 00001098: <Call3>: <Reg8: 24, Reg8: 27, Reg8: 3, Reg8: 25, Reg8: 24>
==> 0000109e: <PutOwnByIndex>: <Reg8: 22, Reg8: 24, UInt8: 1>
==> 000010a2: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 22, string_id: 98>  # String: 'children' (Identifier)
==> 000010a6: <Call3>: <Reg8: 14, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 14>
==> 000010ac: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 14, string_id: 98>  # String: 'children' (Identifier)
==> 000010b0: <Call3>: <Reg8: 9, Reg8: 13, Reg8: 3, Reg8: 11, Reg8: 7>
==> 000010b6: <NewArray>: <Reg8: 7, UInt16: 3>
==> 000010ba: <PutOwnByIndex>: <Reg8: 7, Reg8: 9, UInt8: 0>
==> 000010be: <LoadFromEnvironment>: <Reg8: 16, Reg8: 12, UInt8: 17>
==> 000010c2: <GetByIdShort>: <Reg8: 14, Reg8: 16, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000010c7: <LoadFromEnvironment>: <Reg8: 9, Reg8: 12, UInt8: 14>
==> 000010cb: <GetByIdShort>: <Reg8: 13, Reg8: 9, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000010d0: <NewObject>: <Reg8: 11>
==> 000010d2: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 000010d6: <LoadFromEnvironment>: <Reg8: 9, Reg8: 12, UInt8: 16>
==> 000010da: <GetByIdShort>: <Reg8: 18, Reg8: 9, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000010df: <GetById>: <Reg8: 18, Reg8: 18, UInt8: 87, string_id: 42173>  # String: 'hrLineFullWidth' (Identifier)
==> 000010e5: <PutNewOwnById>: <Reg8: 11, Reg8: 18, string_id: 48631>  # String: 'styleProp' (Identifier)
==> 000010ea: <Call3>: <Reg8: 11, Reg8: 14, Reg8: 3, Reg8: 13, Reg8: 11>
==> 000010f0: <PutOwnByIndex>: <Reg8: 7, Reg8: 11, UInt8: 1>
==> 000010f4: <GetByIdShort>: <Reg8: 18, Reg8: 16, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000010f9: <LoadFromEnvironment>: <Reg8: 14, Reg8: 12, UInt8: 6>
==> 000010fd: <GetByIdShort>: <Reg8: 13, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00001102: <NewObject>: <Reg8: 11>
==> 00001104: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00001108: <GetByIdShort>: <Reg8: 22, Reg8: 9, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000110d: <GetById>: <Reg8: 22, Reg8: 22, UInt8: 88, string_id: 35802>  # String: 'containerBlocks' (Identifier)
==> 00001113: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 22, string_id: 116>  # String: 'style' (Identifier)
==> 00001117: <Call1>: <Reg8: 24, Reg8: 21, Reg8: 3>
==> 0000111b: <GetByIdShort>: <Reg8: 22, Reg8: 24, UInt8: 89, string_id: 180>  # String: 'map' (Identifier)
==> 00001120: <CreateClosure>: <Reg8: 21, Reg8: 15, function_id: 29389>  # Function: [#29389  of 642 bytes]: 3 params @ offset 0x0079020d
==> 00001125: <Call2>: <Reg8: 21, Reg8: 22, Reg8: 24, Reg8: 21>
==> 0000112a: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 21, string_id: 98>  # String: 'children' (Identifier)
==> 0000112e: <Call3>: <Reg8: 11, Reg8: 18, Reg8: 3, Reg8: 13, Reg8: 11>
==> 00001134: <PutOwnByIndex>: <Reg8: 7, Reg8: 11, UInt8: 2>
==> 00001138: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 98>  # String: 'children' (Identifier)
==> 0000113c: <Call3>: <Reg8: 5, Reg8: 6, Reg8: 3, Reg8: 5, Reg8: 4>
==> 00001142: <NewArray>: <Reg8: 4, UInt16: 4>
==> 00001146: <PutOwnByIndex>: <Reg8: 4, Reg8: 5, UInt8: 0>
==> 0000114a: <GetByIdShort>: <Reg8: 7, Reg8: 16, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 0000114f: <LoadFromEnvironment>: <Reg8: 6, Reg8: 12, UInt8: 0>
==> 00001153: <LoadFromEnvironment>: <Reg8: 11, Reg8: 12, UInt8: 1>
==> 00001157: <LoadConstUInt8>: <Reg8: 5, UInt8: 33>
==> 0000115a: <GetByVal>: <Reg8: 5, Reg8: 11, Reg8: 5>
==> 0000115e: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 3, Reg8: 5>
==> 00001163: <GetById>: <Reg8: 6, Reg8: 5, UInt8: 90, string_id: 35252>  # String: 'ScrollView' (Identifier)
==> 00001169: <NewObject>: <Reg8: 5>
==> 0000116b: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 0000116f: <GetByIdShort>: <Reg8: 9, Reg8: 9, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001174: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 91, string_id: 53786>  # String: 'padding33' (Identifier)
==> 0000117a: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 116>  # String: 'style' (Identifier)
==> 0000117e: <GetByIdShort>: <Reg8: 13, Reg8: 16, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001183: <GetByIdShort>: <Reg8: 11, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00001188: <NewObject>: <Reg8: 9>
==> 0000118a: <PutNewOwnByIdShort>: <Reg8: 9, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 0000118e: <GetByIdShort>: <Reg8: 18, Reg8: 16, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001193: <GetById>: <Reg8: 16, Reg8: 14, UInt8: 92, string_id: 33749>  # String: 'FlatList' (Identifier)
==> 00001199: <NewObjectWithBuffer>: <Reg8: 14, UInt16: 7, UInt16: 2, UInt16: 42163, UInt16: 2110>  # Object: {'accessible': false, 'scrollEnabled': true}
==> 000011a3: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 20, string_id: 121>  # String: 'data' (Identifier)
==> 000011a7: <Eq>: <Reg8: 21, Reg8: 20, Reg8: 19>
==> 000011ab: <LoadConstUndefined>: <Reg8: 19>
==> 000011ad: <JmpTrue>: <Addr8: 8, Reg8: 21>  # Address: 000011b5
==> 000011b0: <GetByIdShort>: <Reg8: 19, Reg8: 20, UInt8: 93, string_id: 178>  # String: 'length' (Identifier)
==> 000011b5: <PutNewOwnById>: <Reg8: 14, Reg8: 19, string_id: 53179>  # String: 'initialNumToRender' (Identifier)
==> 000011ba: <CreateClosure>: <Reg8: 19, Reg8: 15, function_id: 29387>  # Function: [#29387 renderItem of 446 bytes]: 2 params @ offset 0x00790038
==> 000011bf: <PutNewOwnById>: <Reg8: 14, Reg8: 19, string_id: 45695>  # String: 'renderItem' (Identifier)
==> 000011c4: <CreateClosure>: <Reg8: 19, Reg8: 15, function_id: 29391>  # Function: [#29391 keyExtractor of 10 bytes]: 2 params @ offset 0x0058ded4
==> 000011c9: <PutNewOwnById>: <Reg8: 14, Reg8: 19, string_id: 50892>  # String: 'keyExtractor' (Identifier)
==> 000011ce: <LoadConstString>: <Reg8: 19, string_id: 3471>  # String: 'ScrollView label' (String)
==> 000011d2: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 19, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
==> 000011d6: <Call3>: <Reg8: 14, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 14>
==> 000011dc: <PutNewOwnByIdShort>: <Reg8: 9, Reg8: 14, string_id: 98>  # String: 'children' (Identifier)
==> 000011e0: <Call3>: <Reg8: 11, Reg8: 13, Reg8: 3, Reg8: 11, Reg8: 9>
==> 000011e6: <NewArray>: <Reg8: 9, UInt16: 2>
==> 000011ea: <PutOwnByIndex>: <Reg8: 9, Reg8: 11, UInt8: 0>
==> 000011ee: <LoadFromEnvironment>: <Reg8: 13, Reg8: 12, UInt8: 17>
==> 000011f2: <GetByIdShort>: <Reg8: 18, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000011f7: <LoadFromEnvironment>: <Reg8: 14, Reg8: 12, UInt8: 6>
==> 000011fb: <GetByIdShort>: <Reg8: 16, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00001200: <NewObject>: <Reg8: 11>
==> 00001202: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00001206: <LoadFromEnvironment>: <Reg8: 19, Reg8: 12, UInt8: 16>
==> 0000120a: <GetByIdShort>: <Reg8: 20, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000120f: <GetById>: <Reg8: 20, Reg8: 20, UInt8: 94, string_id: 42298>  # String: 'showVersion' (Identifier)
==> 00001215: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 20, string_id: 116>  # String: 'style' (Identifier)
==> 00001219: <GetByIdShort>: <Reg8: 22, Reg8: 13, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 0000121e: <GetByIdShort>: <Reg8: 21, Reg8: 14, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00001223: <NewObjectWithBufferLong>: <Reg8: 20, UInt16: 4, UInt16: 2, UInt32: 26822, UInt32: 85578>  # Object: {'testID': 'Version', 'accessibilityLabel': 'Setting Software version'}
==> 00001231: <GetByIdShort>: <Reg8: 24, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001236: <GetById>: <Reg8: 24, Reg8: 24, UInt8: 95, string_id: 39893>  # String: 'versionTitle' (Identifier)
==> 0000123c: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 24, string_id: 116>  # String: 'style' (Identifier)
==> 00001240: <LoadFromEnvironment>: <Reg8: 25, Reg8: 12, UInt8: 0>
==> 00001244: <LoadFromEnvironment>: <Reg8: 24, Reg8: 12, UInt8: 1>
==> 00001248: <GetByVal>: <Reg8: 27, Reg8: 24, Reg8: 26>
==> 0000124c: <Call2>: <Reg8: 27, Reg8: 25, Reg8: 3, Reg8: 27>
==> 00001251: <GetByIdShort>: <Reg8: 28, Reg8: 27, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 00001256: <LoadConstString>: <Reg8: 27, string_id: 34035>  # String: 'version' (Identifier)
==> 0000125a: <Call2>: <Reg8: 27, Reg8: 17, Reg8: 3, Reg8: 27>
==> 0000125f: <Call2>: <Reg8: 28, Reg8: 28, Reg8: 3, Reg8: 27>
==> 00001264: <NewArray>: <Reg8: 27, UInt16: 3>
==> 00001268: <PutOwnByIndex>: <Reg8: 27, Reg8: 28, UInt8: 0>
==> 0000126c: <LoadConstString>: <Reg8: 28, string_id: 721>  # String: ': ' (String)
==> 00001270: <PutOwnByIndex>: <Reg8: 27, Reg8: 28, UInt8: 1>
==> 00001274: <LoadConstUInt8>: <Reg8: 28, UInt8: 34>
==> 00001277: <GetByVal>: <Reg8: 28, Reg8: 24, Reg8: 28>
==> 0000127b: <Call2>: <Reg8: 28, Reg8: 25, Reg8: 3, Reg8: 28>
==> 00001280: <GetById>: <Reg8: 28, Reg8: 28, UInt8: 96, string_id: 46574>  # String: 'appBuildVersion' (Identifier)
==> 00001286: <Call1>: <Reg8: 28, Reg8: 28, Reg8: 3>
==> 0000128a: <PutOwnByIndex>: <Reg8: 27, Reg8: 28, UInt8: 2>
==> 0000128e: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 27, string_id: 98>  # String: 'children' (Identifier)
==> 00001292: <Call3>: <Reg8: 20, Reg8: 22, Reg8: 3, Reg8: 21, Reg8: 20>
==> 00001298: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 20, string_id: 98>  # String: 'children' (Identifier)
==> 0000129c: <Call3>: <Reg8: 11, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 11>
==> 000012a2: <PutOwnByIndex>: <Reg8: 9, Reg8: 11, UInt8: 1>
==> 000012a6: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 98>  # String: 'children' (Identifier)
==> 000012aa: <Call3>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 6, Reg8: 5>
==> 000012b0: <PutOwnByIndex>: <Reg8: 4, Reg8: 5, UInt8: 1>
==> 000012b4: <GetByIdShort>: <Reg8: 9, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000012b9: <LoadFromEnvironment>: <Reg8: 5, Reg8: 12, UInt8: 8>
==> 000012bd: <GetByIdShort>: <Reg8: 7, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000012c2: <NewObjectWithBufferLong>: <Reg8: 6, UInt16: 8, UInt16: 7, UInt32: 36777, UInt32: 85583>  # Object: {'accessible': false, 'accessibilityLabel': 'Blink Card Not Created Balance Low', 'hasDraggableIcon': true, 'ref': null, 'dragIconStyle': null, 'height': 340, 'sheetBackgroundColor': 'white'}
==> 000012d0: <PutById>: <Reg8: 6, Reg8: 10, UInt8: 4, string_id: 123>  # String: 'ref' (Identifier)
==> 000012d6: <GetByIdShort>: <Reg8: 10, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000012db: <GetById>: <Reg8: 10, Reg8: 10, UInt8: 97, string_id: 45670>  # String: 'dragIconStyle' (Identifier)
==> 000012e1: <PutById>: <Reg8: 6, Reg8: 10, UInt8: 5, string_id: 45670>  # String: 'dragIconStyle' (Identifier)
==> 000012e7: <GetByIdShort>: <Reg8: 16, Reg8: 13, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 000012ec: <GetByIdShort>: <Reg8: 11, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 000012f1: <NewObjectWithBufferLong>: <Reg8: 10, UInt16: 4, UInt16: 2, UInt32: 30671, UInt32: 85597>  # Object: {'accessible': false, 'accessibilityLabel': 'container Balance Low'}
==> 000012ff: <GetByIdShort>: <Reg8: 18, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001304: <GetById>: <Reg8: 18, Reg8: 18, UInt8: 98, string_id: 43192>  # String: 'whiteContainer' (Identifier)
==> 0000130a: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 18, string_id: 116>  # String: 'style' (Identifier)
==> 0000130e: <GetByIdShort>: <Reg8: 21, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001313: <GetByIdShort>: <Reg8: 20, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 00001318: <NewObjectWithBufferLong>: <Reg8: 18, UInt16: 4, UInt16: 2, UInt32: 30671, UInt32: 85601>  # Object: {'accessible': false, 'accessibilityLabel': 'Request Container Balance Low'}
==> 00001326: <GetByIdShort>: <Reg8: 22, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000132b: <GetById>: <Reg8: 22, Reg8: 22, UInt8: 99, string_id: 39249>  # String: 'containerViewOneStyle' (Identifier)
==> 00001331: <PutNewOwnByIdShort>: <Reg8: 18, Reg8: 22, string_id: 116>  # String: 'style' (Identifier)
==> 00001335: <GetByIdShort>: <Reg8: 28, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 0000133a: <GetByIdShort>: <Reg8: 27, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 0000133f: <NewObjectWithBufferLong>: <Reg8: 22, UInt16: 4, UInt16: 2, UInt32: 30671, UInt32: 85605>  # Object: {'accessible': false, 'accessibilityLabel': 'Heading container Balance Low'}
==> 0000134d: <GetByIdShort>: <Reg8: 29, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001352: <GetById>: <Reg8: 31, Reg8: 29, UInt8: 100, string_id: 48296>  # String: 'reportIssueView' (Identifier)
==> 00001358: <NewArray>: <Reg8: 29, UInt16: 1>
==> 0000135c: <PutOwnByIndex>: <Reg8: 29, Reg8: 31, UInt8: 0>
==> 00001360: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 29, string_id: 116>  # String: 'style' (Identifier)
==> 00001364: <GetByIdShort>: <Reg8: 32, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001369: <GetByIdShort>: <Reg8: 31, Reg8: 14, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 0000136e: <NewObjectWithBufferLong>: <Reg8: 29, UInt16: 5, UInt16: 3, UInt32: 35794, UInt32: 85609>  # Object: {'accessible': false, 'testID': 'Create Blink Code Error', 'accessibilityLabel': 'cannot Create Blink Code Balance Low'}
==> 0000137c: <GetByIdShort>: <Reg8: 33, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001381: <GetById>: <Reg8: 34, Reg8: 33, UInt8: 101, string_id: 41071>  # String: 'chargeHistoryTextStyle' (Identifier)
==> 00001387: <NewArray>: <Reg8: 33, UInt16: 1>
==> 0000138b: <PutOwnByIndex>: <Reg8: 33, Reg8: 34, UInt8: 0>
==> 0000138f: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 33, string_id: 116>  # String: 'style' (Identifier)
==> 00001393: <GetByVal>: <Reg8: 33, Reg8: 24, Reg8: 26>
==> 00001397: <Call2>: <Reg8: 33, Reg8: 25, Reg8: 3, Reg8: 33>
==> 0000139c: <GetByIdShort>: <Reg8: 34, Reg8: 33, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 000013a1: <LoadConstString>: <Reg8: 33, string_id: 43220>  # String: 'createBlinkCodeError' (Identifier)
==> 000013a5: <Call2>: <Reg8: 33, Reg8: 17, Reg8: 3, Reg8: 33>
==> 000013aa: <Call2>: <Reg8: 33, Reg8: 34, Reg8: 3, Reg8: 33>
==> 000013af: <PutNewOwnByIdShort>: <Reg8: 29, Reg8: 33, string_id: 98>  # String: 'children' (Identifier)
==> 000013b3: <Call3>: <Reg8: 29, Reg8: 32, Reg8: 3, Reg8: 31, Reg8: 29>
==> 000013b9: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 29, string_id: 98>  # String: 'children' (Identifier)
==> 000013bd: <Call3>: <Reg8: 22, Reg8: 28, Reg8: 3, Reg8: 27, Reg8: 22>
==> 000013c3: <PutNewOwnByIdShort>: <Reg8: 18, Reg8: 22, string_id: 98>  # String: 'children' (Identifier)
==> 000013c7: <Call3>: <Reg8: 20, Reg8: 21, Reg8: 3, Reg8: 20, Reg8: 18>
==> 000013cd: <NewArray>: <Reg8: 18, UInt16: 4>
==> 000013d1: <PutOwnByIndex>: <Reg8: 18, Reg8: 20, UInt8: 0>
==> 000013d5: <GetByIdShort>: <Reg8: 22, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000013da: <GetByIdShort>: <Reg8: 21, Reg8: 14, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 000013df: <NewObjectWithBufferLong>: <Reg8: 20, UInt16: 6, UInt16: 4, UInt32: 32703, UInt32: 85615>  # Object: {'testID': 'Insufficient balance to generate Blink Code.', 'accessibilityLabel': 'please Wait Not Created Blink Card Balance Low', 'numberOfLines': 4, 'ellipsizeMode': 'tail'}
==> 000013ed: <GetByIdShort>: <Reg8: 27, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000013f2: <GetById>: <Reg8: 27, Reg8: 27, UInt8: 102, string_id: 48336>  # String: 'descriptionText' (Identifier)
==> 000013f8: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 27, string_id: 116>  # String: 'style' (Identifier)
==> 000013fc: <LoadConstString>: <Reg8: 27, string_id: 43221>  # String: 'createBlinkCodeErrorDesc' (Identifier)
==> 00001400: <Call2>: <Reg8: 27, Reg8: 17, Reg8: 3, Reg8: 27>
==> 00001405: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 27, string_id: 98>  # String: 'children' (Identifier)
==> 00001409: <Call3>: <Reg8: 20, Reg8: 22, Reg8: 3, Reg8: 21, Reg8: 20>
==> 0000140f: <PutOwnByIndex>: <Reg8: 18, Reg8: 20, UInt8: 1>
==> 00001413: <GetByIdShort>: <Reg8: 22, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001418: <LoadFromEnvironment>: <Reg8: 12, Reg8: 12, UInt8: 13>
==> 0000141c: <GetByIdShort>: <Reg8: 21, Reg8: 12, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001421: <NewObjectWithBuffer>: <Reg8: 20, UInt16: 5, UInt16: 5, UInt16: 30716, UInt16: 60314>  # Object: {'title': null, 'variant': 'primary', 'onPress': null, 'backgroundTheme': 'light', 'horizontalMargin': true}
==> 0000142b: <GetByVal>: <Reg8: 27, Reg8: 24, Reg8: 26>
==> 0000142f: <Call2>: <Reg8: 27, Reg8: 25, Reg8: 3, Reg8: 27>
==> 00001434: <GetByIdShort>: <Reg8: 28, Reg8: 27, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 00001439: <LoadConstString>: <Reg8: 27, string_id: 47461>  # String: 'updatePaymentInfo' (Identifier)
==> 0000143d: <Call2>: <Reg8: 27, Reg8: 17, Reg8: 3, Reg8: 27>
==> 00001442: <Call2>: <Reg8: 27, Reg8: 28, Reg8: 3, Reg8: 27>
==> 00001447: <PutById>: <Reg8: 20, Reg8: 27, UInt8: 6, string_id: 239>  # String: 'title' (Identifier)
==> 0000144d: <CreateClosure>: <Reg8: 27, Reg8: 15, function_id: 29385>  # Function: [#29385 navigateToPaymentScreen of 49 bytes]: 1 params @ offset 0x0078ffe8
==> 00001452: <PutById>: <Reg8: 20, Reg8: 27, UInt8: 7, string_id: 202>  # String: 'onPress' (Identifier)
==> 00001458: <Call3>: <Reg8: 20, Reg8: 22, Reg8: 3, Reg8: 21, Reg8: 20>
==> 0000145e: <PutOwnByIndex>: <Reg8: 18, Reg8: 20, UInt8: 2>
==> 00001462: <GetByIdShort>: <Reg8: 22, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001467: <GetByIdShort>: <Reg8: 21, Reg8: 12, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 0000146c: <NewObjectWithBuffer>: <Reg8: 20, UInt16: 5, UInt16: 5, UInt16: 30716, UInt16: 58657>  # Object: {'title': null, 'variant': 'secondary', 'onPress': null, 'backgroundTheme': 'light', 'horizontalMargin': true}
==> 00001476: <GetByVal>: <Reg8: 24, Reg8: 24, Reg8: 26>
==> 0000147a: <Call2>: <Reg8: 24, Reg8: 25, Reg8: 3, Reg8: 24>
==> 0000147f: <GetByIdShort>: <Reg8: 25, Reg8: 24, UInt8: 38, string_id: 229>  # String: 'startCase' (Identifier)
==> 00001484: <LoadConstString>: <Reg8: 24, string_id: 34522>  # String: 'cancel' (Identifier)
==> 00001488: <Call2>: <Reg8: 24, Reg8: 17, Reg8: 3, Reg8: 24>
==> 0000148d: <Call2>: <Reg8: 24, Reg8: 25, Reg8: 3, Reg8: 24>
==> 00001492: <PutById>: <Reg8: 20, Reg8: 24, UInt8: 6, string_id: 239>  # String: 'title' (Identifier)
==> 00001498: <CreateClosure>: <Reg8: 24, Reg8: 15, function_id: 29386>  # Function: [#29386 closeBottomSheet of 31 bytes]: 1 params @ offset 0x00790019
==> 0000149d: <PutById>: <Reg8: 20, Reg8: 24, UInt8: 7, string_id: 202>  # String: 'onPress' (Identifier)
==> 000014a3: <Call3>: <Reg8: 20, Reg8: 22, Reg8: 3, Reg8: 21, Reg8: 20>
==> 000014a9: <PutOwnByIndex>: <Reg8: 18, Reg8: 20, UInt8: 3>
==> 000014ad: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 18, string_id: 98>  # String: 'children' (Identifier)
==> 000014b1: <Call3>: <Reg8: 10, Reg8: 16, Reg8: 3, Reg8: 11, Reg8: 10>
==> 000014b7: <PutNewOwnByIdShort>: <Reg8: 6, Reg8: 10, string_id: 98>  # String: 'children' (Identifier)
==> 000014bb: <Call3>: <Reg8: 6, Reg8: 9, Reg8: 3, Reg8: 7, Reg8: 6>
==> 000014c1: <PutOwnByIndex>: <Reg8: 4, Reg8: 6, UInt8: 2>
==> 000014c5: <GetByIdShort>: <Reg8: 7, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000014ca: <GetByIdShort>: <Reg8: 6, Reg8: 5, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000014cf: <NewObjectWithBufferLong>: <Reg8: 5, UInt16: 7, UInt16: 6, UInt32: 42180, UInt32: 72145>  # Object: {'accessible': false, 'hasDraggableIcon': true, 'ref': null, 'dragIconStyle': null, 'height': 260, 'sheetBackgroundColor': 'white'}
==> 000014dd: <PutById>: <Reg8: 5, Reg8: 8, UInt8: 4, string_id: 123>  # String: 'ref' (Identifier)
==> 000014e3: <GetByIdShort>: <Reg8: 8, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000014e8: <GetById>: <Reg8: 8, Reg8: 8, UInt8: 97, string_id: 45670>  # String: 'dragIconStyle' (Identifier)
==> 000014ee: <PutById>: <Reg8: 5, Reg8: 8, UInt8: 5, string_id: 45670>  # String: 'dragIconStyle' (Identifier)
==> 000014f4: <GetByIdShort>: <Reg8: 10, Reg8: 13, UInt8: 55, string_id: 169>  # String: 'jsxs' (Identifier)
==> 000014f9: <GetByIdShort>: <Reg8: 9, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 000014fe: <NewObject>: <Reg8: 8>
==> 00001500: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00001504: <GetByIdShort>: <Reg8: 11, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001509: <GetById>: <Reg8: 11, Reg8: 11, UInt8: 98, string_id: 43192>  # String: 'whiteContainer' (Identifier)
==> 0000150f: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 11, string_id: 116>  # String: 'style' (Identifier)
==> 00001513: <GetByIdShort>: <Reg8: 18, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001518: <GetByIdShort>: <Reg8: 16, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 0000151d: <NewObject>: <Reg8: 11>
==> 0000151f: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00001523: <GetByIdShort>: <Reg8: 20, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001528: <GetById>: <Reg8: 20, Reg8: 20, UInt8: 99, string_id: 39249>  # String: 'containerViewOneStyle' (Identifier)
==> 0000152e: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 20, string_id: 116>  # String: 'style' (Identifier)
==> 00001532: <GetByIdShort>: <Reg8: 22, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 00001537: <GetByIdShort>: <Reg8: 21, Reg8: 14, UInt8: 56, string_id: 30>  # String: 'View' (Identifier)
==> 0000153c: <NewObject>: <Reg8: 20>
==> 0000153e: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 23, string_id: 69>  # String: 'accessible' (Identifier)
==> 00001542: <GetByIdShort>: <Reg8: 23, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001547: <GetById>: <Reg8: 24, Reg8: 23, UInt8: 100, string_id: 48296>  # String: 'reportIssueView' (Identifier)
==> 0000154d: <NewArray>: <Reg8: 23, UInt16: 1>
==> 00001551: <PutOwnByIndex>: <Reg8: 23, Reg8: 24, UInt8: 0>
==> 00001555: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 23, string_id: 116>  # String: 'style' (Identifier)
==> 00001559: <GetByIdShort>: <Reg8: 25, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 0000155e: <GetByIdShort>: <Reg8: 24, Reg8: 14, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 00001563: <NewObjectWithBufferLong>: <Reg8: 23, UInt16: 5, UInt16: 3, UInt32: 31459, UInt32: 85628>  # Object: {'testID': 'Setting Invalid Password Text', 'accessible': false, 'accessibilityLabel': 'Setting Invalid Password Text'}
==> 00001571: <GetByIdShort>: <Reg8: 26, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001576: <GetById>: <Reg8: 27, Reg8: 26, UInt8: 101, string_id: 41071>  # String: 'chargeHistoryTextStyle' (Identifier)
==> 0000157c: <NewArray>: <Reg8: 26, UInt16: 1>
==> 00001580: <PutOwnByIndex>: <Reg8: 26, Reg8: 27, UInt8: 0>
==> 00001584: <PutNewOwnByIdShort>: <Reg8: 23, Reg8: 26, string_id: 116>  # String: 'style' (Identifier)
==> 00001588: <LoadConstString>: <Reg8: 26, string_id: 105>  # String: 'current' (Identifier)
==> 0000158c: <Call2>: <Reg8: 29, Reg8: 17, Reg8: 3, Reg8: 26>
==> 00001591: <LoadConstString>: <Reg8: 26, string_id: 34748>  # String: 'password' (Identifier)
==> 00001595: <Call2>: <Reg8: 28, Reg8: 17, Reg8: 3, Reg8: 26>
==> 0000159a: <GetGlobalObject>: <Reg8: 26>
==> 0000159c: <TryGetById>: <Reg8: 26, Reg8: 26, UInt8: 103, string_id: 23>  # String: 'HermesInternal' (Identifier)
==> 000015a2: <GetByIdShort>: <Reg8: 27, Reg8: 26, UInt8: 104, string_id: 107>  # String: 'concat' (Identifier)
==> 000015a7: <LoadConstString>: <Reg8: 26, string_id: 33666>  # String: ' ' (Identifier)
==> 000015ab: <Call4>: <Reg8: 26, Reg8: 27, Reg8: 30, Reg8: 29, Reg8: 26, Reg8: 28>
==> 000015b2: <PutNewOwnByIdShort>: <Reg8: 23, Reg8: 26, string_id: 98>  # String: 'children' (Identifier)
==> 000015b6: <Call3>: <Reg8: 23, Reg8: 25, Reg8: 3, Reg8: 24, Reg8: 23>
==> 000015bc: <PutNewOwnByIdShort>: <Reg8: 20, Reg8: 23, string_id: 98>  # String: 'children' (Identifier)
==> 000015c0: <Call3>: <Reg8: 20, Reg8: 22, Reg8: 3, Reg8: 21, Reg8: 20>
==> 000015c6: <PutNewOwnByIdShort>: <Reg8: 11, Reg8: 20, string_id: 98>  # String: 'children' (Identifier)
==> 000015ca: <Call3>: <Reg8: 16, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 11>
==> 000015d0: <NewArray>: <Reg8: 11, UInt16: 3>
==> 000015d4: <PutOwnByIndex>: <Reg8: 11, Reg8: 16, UInt8: 0>
==> 000015d8: <GetByIdShort>: <Reg8: 18, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 000015dd: <GetByIdShort>: <Reg8: 16, Reg8: 14, UInt8: 65, string_id: 44>  # String: 'Text' (Identifier)
==> 000015e2: <NewObjectWithBufferLong>: <Reg8: 14, UInt16: 7, UInt16: 5, UInt32: 40566, UInt32: 85635>  # Object: {'testID': 'Setting Invalid password description', 'accessible': false, 'accessibilityLabel': 'Setting Invalid password description', 'numberOfLines': 4, 'ellipsizeMode': 'tail'}
==> 000015f0: <GetByIdShort>: <Reg8: 19, Reg8: 19, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 000015f5: <GetById>: <Reg8: 19, Reg8: 19, UInt8: 102, string_id: 48336>  # String: 'descriptionText' (Identifier)
==> 000015fb: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 19, string_id: 116>  # String: 'style' (Identifier)
==> 000015ff: <LoadConstString>: <Reg8: 19, string_id: 35920>  # String: 'tenFailAttempt' (Identifier)
==> 00001603: <Call2>: <Reg8: 19, Reg8: 17, Reg8: 3, Reg8: 19>
==> 00001608: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 19, string_id: 98>  # String: 'children' (Identifier)
==> 0000160c: <Call3>: <Reg8: 14, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 14>
==> 00001612: <PutOwnByIndex>: <Reg8: 11, Reg8: 14, UInt8: 1>
==> 00001616: <GetByIdShort>: <Reg8: 14, Reg8: 13, UInt8: 59, string_id: 168>  # String: 'jsx' (Identifier)
==> 0000161b: <GetByIdShort>: <Reg8: 13, Reg8: 12, UInt8: 6, string_id: 122>  # String: 'default' (Identifier)
==> 00001620: <NewObjectWithBuffer>: <Reg8: 12, UInt16: 5, UInt16: 5, UInt16: 30716, UInt16: 60314>  # Object: {'title': null, 'variant': 'primary', 'onPress': null, 'backgroundTheme': 'light', 'horizontalMargin': true}
==> 0000162a: <LoadConstString>: <Reg8: 16, string_id: 35363>  # String: 'ok' (Identifier)
==> 0000162e: <Call2>: <Reg8: 16, Reg8: 17, Reg8: 3, Reg8: 16>
==> 00001633: <PutById>: <Reg8: 12, Reg8: 16, UInt8: 6, string_id: 239>  # String: 'title' (Identifier)
==> 00001639: <CreateClosure>: <Reg8: 15, Reg8: 15, function_id: 29392>  # Function: [#29392 onPress of 47 bytes]: 1 params @ offset 0x007904a6
==> 0000163e: <PutById>: <Reg8: 12, Reg8: 15, UInt8: 7, string_id: 202>  # String: 'onPress' (Identifier)
==> 00001644: <Call3>: <Reg8: 12, Reg8: 14, Reg8: 3, Reg8: 13, Reg8: 12>
==> 0000164a: <PutOwnByIndex>: <Reg8: 11, Reg8: 12, UInt8: 2>
==> 0000164e: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 11, string_id: 98>  # String: 'children' (Identifier)
==> 00001652: <Call3>: <Reg8: 8, Reg8: 10, Reg8: 3, Reg8: 9, Reg8: 8>
==> 00001658: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 8, string_id: 98>  # String: 'children' (Identifier)
==> 0000165c: <Call3>: <Reg8: 5, Reg8: 7, Reg8: 3, Reg8: 6, Reg8: 5>
==> 00001662: <PutOwnByIndex>: <Reg8: 4, Reg8: 5, UInt8: 3>
==> 00001666: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
==> 0000166a: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
==> 00001670: <Ret>: <Reg8: 0>
```

### Function 13010 — retained listing (more.txt)

```text
=> [Function #13010 "" of 23 bytes]: 8 params, frame size=2, strict=0, exc handler=0, debug info=0  @ offset 0x004ddd36

Bytecode listing:

==> 00000000: <NewObjectWithBuffer>: <Reg8: 1, UInt16: 131, UInt16: 131, UInt16: 27157, UInt16: 41314>  # Object: {'locations': 'v1/locations/filter', 'ports': 'v1/locations', 'pricing': 'mobile/v1/prices', 'setFavourite': 'mobile/v1/locations/favourite', 'favourite': 'mobile/v1/locations/favourite', 'connectorType': 'v1/connector-types', 'startCharging': 'mobile/v1/station-actions/ports/{portId}/start', 'stopCharging': 'mobile/v1/station-actions/ports/{portId}/stop', 'guestStartCharging': 'guestmobile/v1/station-actions/ports/{portId}/start', 'guestStopCharging': 'guestmobile/v1/station-actions/ports/{portId}/stop', 'amenitiesType': 'mobile/drivers/ammenity-types', 'vehicleChargingData': 'mobile/v1/vehicles/{vehicleId}/drivers/{driverId}?isHome=', 'reportIssueList': 'v1/locations/report-issues', 'reportIssue': 'mobile/v1/locations/report-issues', 'sessionHistory': 'mobile/v1/users/session-history?isHome=', 'getScheduleSetting': 'mobile/v1/home-charger/schedules', 'addCashOptions': 'mobile/v1/getReloadAmounts', 'support': 'mobile/v1/users/support-url', 'chargerSchedule': 'mobile/v1/users/charger-schedule', 'chargeHistory': 'mobile/v1/users/charging-session-history', 'rateData': 'v1/ports/', 'getCountries': 'v1/countries', 'getStatesByCountry': 'v1/states', 'users': 'mobile/v1/users', 'users_post': 'v1/users', 'invoiceHistory': 'mobile/v1/users/invoice-history', 'locationSchedule': 'v1/locations/', 'getMake': 'mobile/v1/vehicles/make/', 'getModel': 'mobile/v1/vehicles/model/', 'getVehicleList': 'mobile/v1/vehicles/drivers', 'addVehicle': 'mobile/v1/vehicles', 'updateVehicle': 'mobile/v1/vehicles', 'deleteVehicle': 'mobile/v1/vehicles/{vehicleId}', 'preferredLang': 'mobile/v1/users/preferred-language', 'saveProfileImage': 'mobile/v1/users/profile-image', 'tokenize': 'mobile/v1/users/tokenize', 'guestTokenize': 'guestmobile/v1/users/tokenize', 'deviceTokens': 'mobile/v1/users/device-tokens', 'healthCheck': 'mobile/v1/users/health-check', 'guestHealthCheck': 'guestmobile/v1/users/health-check', 'activeSessions': 'mobile/v1/active-sessions?isHome=false', 'guestChargingActiveSessions': 'guestmobile/v1/active-sessions?isHome=false', 'rfidCards': 'mobile/v1/rfids/users', 'deleteRfidCards': 'mobile/v1/rfids/rfidIds/', 'updateRfidCards': 'mobile/v1/rfids/serial-numbers/', 'notificationPreferences': 'mobile/v1/notification-preferences', 'notificationUserPreferences': 'mobile/v1/users/notification-preference', 'guestAccount': 'v1/guest-account', 'resendEmail': 'v1/users/initiate-verify-email', 'validatePassword': 'mobile/v1/users/validate-current-password', 'updatePassword': 'mobile/v1/users/update-password', 'postHomeCharger': 'mobile/v2/home-charger', 'getHomeCharger': 'mobile/v2/home-charger', 'putS4Charger': 'mobile/v2/home-charger', 'deleteHomeCharger': 'mobile/v2/home-charger/{chargerId}', 'putSetReminder': 'mobile/v1/home-charger/reminder-settings', 'invoiceReceipt': 'mobile/v1/charging-sessions/{chargingSessionIdUpdate}/invoice-details', 'hq200activeSessions': 'mobile/v1/active-sessions?isHome=true', 'createBlinkCode': 'mobile/v1/blink-codes/users', 'refreshToken': '/realms/{realms}/protocol/openid-connect/token', 'logout': '/realms/{realms}/protocol/openid-connect/logout', 'sessionHistoryWithLimit': 'mobile/v1/charging-sessions', 'saveLoginTime': 'mobile/v1/users/save-login-time', 'disableDeviceTokens': 'mobile/v1/users/disable-device-token', 'requestRfidCard': 'mobile/v1/rfids/request-rfid', 'homeChargerV2': 'mobile/v2/home-charger', 'connectToStation': 'SemaConnect/connection', 'getStationConfiguration': 'SemaConnect/configurations', 'setAmperage': 'SemaConnect/ampere', 'wifiListAccess': 'SemaConnect/accesspoints', 'setConfiguration': 'SemaConnect/configuration', 'getStationMaxAmps': 'SemaConnect/ChargeStationConfiguration', 'turnOffWifi': 'SemaConnect/shutdowndeviceap', 'getInvitationCode': 'membership/api/index.php/host_details?location_id={locationId}', 'getMemberInvitationRequest': 'membership/api/index.php/membership_invitation_requests', 'membershipInvitationCode': 'membership/api/index.php/membership', 'requestMembershipAccess': 'membership/api/index.php/request_membership', 'activeSessionsHomeCharger': 'mobile/v2/home-charger/active-sessions', 'remoteStartSemaCharger': 'ocppapi/1.0/index.php/mobile/v1/station-actions/ports/{portId}/start', 'remoteStopSemaCharger': 'ocppapi/1.0/index.php/mobile/v1/station-actions/ports/{portId}/stop', 'getPaymentOption': 'pricing/api/index.php/charger_payment_option?location_id={locationId}', 'getPaymentOptionStation': 'pricing/api/index.php/charger_payment_option?port_id={portId}', 'chargeHistoryApi_V2': 'mobile/v2/home-charger/aggregated/charging-session-history', 'chargingSessionByCharger': 'mobile/v2/home-charger/charging-sessions', 'chargerV2': 'mobile/v2/home-charger/{chargerId}', 'installChargerUpdateV1': 'mobile/v1/home-charger/installFirmware/{chargerId}', 'tAndC': 'mobile/v1/tnc/all?countryId=', 'pricingPlan': 'pricing/api/index.php/flexi_pricing', 'estimatePrice': 'pricing/api/index.php/locations/{locationId}', 's4ModeChanges': 'ocppapi/1.0/index.php/mobile/v1/updateAccess/station', 'manageUserWaitList': 'waitlist/api/index.php/manage_user_wait_list', 'getLocationWaitListStatus': 'waitlist/api/index.php/location_waitlist_status?location_id={locationId}', 'acceptDeclineWaitListApi': 'waitlist/api/index.php/manage_notification', 'waitListLocationDetails': 'waitlist/api/index.php/available_station?location_id={locationId}', 'diagnosis': 'v1/diagnosis/api', 'privateStations': 'membership/api/index.php/user_private_access_location', 'sentReceiptApi': 'mobile/v1/charging-session/sent-receipt/{chargingSessionIdUpdate}', 'downloadReceiptApi': 'mobile/v1/charging-session/download-receipt/{chargingSessionIdUpdate}', 'appUpdateVersions': 'v1/app-update-versions', 'searchSerialNum': 'mobile/v1/stations/by-serial-number?serialNumber=', 'newPricingPlan': 'v1/pricing/port/{portId}/applied-pricing', 'invoiceReceipt_v2': 'mobile/v1/charging-sessions/{chargingSessionIdUpdate}/new-invoice-details', 'searchSerialNum_v1_New': 'v1/stations/by-serial-number?portId=', 'locations_v2': 'v2/locations/filter', 'connectorType_v2': 'v2/connector-types', 'ports_v2': 'v2/locations/{id}/locationDetails?partyId={partyId}&countryCode={countryCode}', 'stationDetails': 'v2/stations/{id}/stationDetails?partyId={partyId}&countryCode={countryCode}', 'tariffDetails': 'v2/locations/tariffData/{id}?partyId={partyId}&countryCode={countryCode}', 'chargeHistory_v2': 'mobile/v2/users/charging-session-history', 'roamingPartnerReceipt': 'mobile/v2/users/charging-sessions/{chargingSessionIdUpdate}/invoice-details', 'sentReceiptApi_v2': 'mobile/v2/users/charging-session/sent-receipt/{chargingSessionIdUpdate}', 'downloadReceiptApi_v2': 'mobile/v2/users/charging-session/download-receipt/{chargingSessionIdUpdate}', 'startCharging_v2': 'mobile/v2/station-actions/station/start?evseId={id}&partyId={partyId}&countryCode={countryCode}', 'stopCharging_v2': 'mobile/v2/station-actions/station/stop?evseId={id}&partyId={partyId}&countryCode={countryCode}', 'searchSerialNum_v2': 'v2/stations/search-stations-by-key?key=', 'directPaymentUrl': 'evse/{id}?partyId={partyId}&countryCode={countryCode}', 'reportIssue_v2': 'mobile/v2/report-issues/submit', 'reportIssueList_v2': 'mobile/v2/report-issues/list', 'multiActiveSessions': 'mobile/v2/users/active-sessions', 'privateStations_v2': 'mobile/v1/locations/linked-locations', 'reportIssue_v3': 'mobile/v3/report-issues/submit', 'clearDues': 'mobile/v1/users/charge-balance', 'getMQ200Serials': 'v1/stations/get-mq-serials', 'actuator': 'mobile/actuator/health', 'deleteCard': 'mobile/v1/users/remove-credit-card', 'cryptoEnable_ports': 'v2/locations', 'cryptoEnable_startCharging': 'mobile/v3/station-actions/ports/{portId}/start', 'cryptoPaymentLink': 'mobile/v1/payment/link', 'threeDsAuth': 'mobile/v1/users/creditCard/3ds/authenticate/before-authorization', 'guestAuthInfo': 'v1/guest-account/authorization/details', 'memberAuthInfo': 'v1/users/authorization/details'}
==> 0000000a: <LoadParam>: <Reg8: 0, UInt8: 5>
==> 0000000d: <PutById>: <Reg8: 0, Reg8: 1, UInt8: 1, string_id: 133>  # String: 'exports' (Identifier)
==> 00000013: <LoadConstUndefined>: <Reg8: 0>
==> 00000015: <Ret>: <Reg8: 0>
```

### Function 13479 — retained listing (selected.txt)

```text
=> [Function #13479 "" of 37 bytes]: 1 params, frame size=12, strict=0, exc handler=0, debug info=0  @ offset 0x004e6e3b

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 0>
==> 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
==> 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
==> 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 0000000e: <LoadConstUndefined>: <Reg8: 2>
==> 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 13480>  # Function: [#13480  of 9 bytes]: 5 params @ offset 0x004e6e60
==> 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
==> 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
==> 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 13482>  # Function: [#13482 postMethod of 29 bytes]: 5 params @ offset 0x003f26dd
==> 00000023: <Ret>: <Reg8: 0>
```

### Function 13480 — retained listing (selected.txt)

```text
=> [Function #13480 "" of 9 bytes]: 5 params, frame size=1, strict=0, exc handler=0, debug info=0  @ offset 0x004e6e60

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 0>
==> 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 13481>  # Function: [#13481 ?anon_0_ of 166 bytes]: 5 params @ offset 0x004e6e69
==> 00000007: <Ret>: <Reg8: 0>
```

### Function 13481 — retained listing (selected.txt)

```text
=> [Function #13481 "?anon_0_" of 166 bytes]: 5 params, frame size=23, strict=0, exc handler=1, debug info=0  @ offset 0x004e6e69
  [Exception handlers: [start=0x58, end=0x8d, target=0x93] ]

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 3>
==> 00000004: <JmpTrueLong>: <Addr32: 159, Reg8: 3>  # Address: 000000a3
==> 0000000a: <LoadConstUndefined>: <Reg8: 5>
==> 0000000c: <LoadConstUndefined>: <Reg8: 6>
==> 0000000e: <LoadParam>: <Reg8: 9, UInt8: 1>
==> 00000011: <LoadParam>: <Reg8: 8, UInt8: 2>
==> 00000014: <LoadParam>: <Reg8: 2, UInt8: 3>
==> 00000017: <LoadParam>: <Reg8: 1, UInt8: 4>
==> 0000001a: <LoadConstUndefined>: <Reg8: 7>
==> 0000001c: <LoadConstUndefined>: <Reg8: 10>
==> 0000001e: <GetArgumentsLength>: <Reg8: 3, Reg8: 6>
==> 00000021: <LoadConstUInt8>: <Reg8: 4, UInt8: 4>
==> 00000024: <Greater>: <Reg8: 11, Reg8: 3, Reg8: 4>
==> 00000028: <LoadConstInt>: <Reg8: 12, Imm32: 45000>
==> 0000002e: <Mov>: <Reg8: 3, Reg8: 12>
==> 00000031: <JmpFalse>: <Addr8: 18, Reg8: 11>  # Address: 00000043
==> 00000034: <GetArgumentsPropByVal>: <Reg8: 11, Reg8: 4, Reg8: 6>
==> 00000038: <Mov>: <Reg8: 3, Reg8: 12>
==> 0000003b: <JStrictEqual>: <Addr8: 8, Reg8: 11, Reg8: 5>  # Address: 00000043
==> 0000003f: <GetArgumentsPropByVal>: <Reg8: 3, Reg8: 4, Reg8: 6>
==> 00000043: <Mov>: <Reg8: 7, Reg8: 3>
==> 00000046: <GetEnvironment>: <Reg8: 3, UInt8: 2>
==> 00000049: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 4>
==> 0000004d: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 00000052: <GetById>: <Reg8: 10, Reg8: 4, UInt8: 2, string_id: 42794>  # String: 'API_BASE_URL' (Identifier)
==> 00000058: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 7>
==> 0000005c: <GetByIdShort>: <Reg8: 6, Reg8: 4, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 00000061: <NewObject>: <Reg8: 4>
==> 00000063: <LoadConstString>: <Reg8: 11, string_id: 9647>  # String: 'POST' (String)
==> 00000067: <PutNewOwnById>: <Reg8: 4, Reg8: 11, string_id: 35456>  # String: 'method' (Identifier)
==> 0000006c: <Add>: <Reg8: 9, Reg8: 10, Reg8: 9>
==> 00000070: <PutNewOwnById>: <Reg8: 4, Reg8: 9, string_id: 34090>  # String: 'url' (Identifier)
==> 00000075: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 8, string_id: 121>  # String: 'data' (Identifier)
==> 00000079: <PutNewOwnById>: <Reg8: 4, Reg8: 7, string_id: 36092>  # String: 'timeout' (Identifier)
==> 0000007e: <Call2>: <Reg8: 4, Reg8: 6, Reg8: 5, Reg8: 4>
==> 00000083: <SaveGenerator>: <Addr8: 4>  # Address: 00000087
==> 00000085: <Ret>: <Reg8: 4>
==> 00000087: <ResumeGenerator>: <Reg8: 4, Reg8: 6>
==> 0000008a: <JmpTrue>: <Addr8: 6, Reg8: 6>  # Address: 00000090
==> 0000008d: <CompleteGenerator>: <>
==> 0000008e: <Ret>: <Reg8: 4>
==> 00000090: <CompleteGenerator>: <>
==> 00000091: <Ret>: <Reg8: 4>
==> 00000093: <Catch>: <Reg8: 4>
==> 00000095: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 9>
==> 00000099: <Call4>: <Reg8: 1, Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 2, Reg8: 1>
==> 000000a0: <CompleteGenerator>: <>
==> 000000a1: <Ret>: <Reg8: 1>
==> 000000a3: <CompleteGenerator>: <>
==> 000000a4: <Ret>: <Reg8: 0>
```

### Function 13482 — retained listing (selected.txt)

```text
=> [Function #13482 "postMethod" of 29 bytes]: 5 params, frame size=13, strict=0, exc handler=0, debug info=0  @ offset 0x003f26dd

Bytecode listing:

==> 00000000: <LoadConstUndefined>: <Reg8: 0>
==> 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
==> 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
==> 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
==> 0000000e: <ReifyArguments>: <Reg8: 0>
==> 00000010: <Mov>: <Reg8: 1, Reg8: 0>
==> 00000013: <LoadThisNS>: <Reg8: 0>
==> 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
==> 0000001b: <Ret>: <Reg8: 0>
```

### Function 13866 — retained listing (selected.txt)

```text
=> [Function #13866 "" of 339 bytes]: 8 params, frame size=20, strict=0, exc handler=0, debug info=0  @ offset 0x004eeb19

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 3>
==> 00000002: <LoadParam>: <Reg8: 5, UInt8: 2>
==> 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
==> 00000008: <LoadParam>: <Reg8: 6, UInt8: 7>
==> 0000000b: <StoreToEnvironment>: <Reg8: 3, UInt8: 0, Reg8: 5>
==> 0000000f: <StoreToEnvironment>: <Reg8: 3, UInt8: 1, Reg8: 6>
==> 00000013: <LoadConstZero>: <Reg8: 0>
==> 00000015: <GetByVal>: <Reg8: 1, Reg8: 6, Reg8: 0>
==> 00000019: <LoadConstUndefined>: <Reg8: 0>
==> 0000001b: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 0, Reg8: 1>
==> 00000020: <GetGlobalObject>: <Reg8: 1>
==> 00000022: <TryGetById>: <Reg8: 9, Reg8: 1, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
==> 00000028: <GetByIdShort>: <Reg8: 8, Reg8: 9, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
==> 0000002d: <NewObject>: <Reg8: 7>
==> 0000002f: <LoadConstTrue>: <Reg8: 1>
==> 00000031: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 1, string_id: 252>  # String: 'value' (Identifier)
==> 00000035: <LoadConstString>: <Reg8: 1, string_id: 60>  # String: '__esModule' (Identifier)
==> 00000039: <Call4>: <Reg8: 1, Reg8: 8, Reg8: 9, Reg8: 2, Reg8: 1, Reg8: 7>
==> 00000040: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 00000046: <LoadConstUInt8>: <Reg8: 1, UInt8: 1>
==> 00000049: <GetByVal>: <Reg8: 1, Reg8: 6, Reg8: 1>
==> 0000004d: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 0, Reg8: 1>
==> 00000052: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1>
==> 00000057: <StoreToEnvironment>: <Reg8: 3, UInt8: 2, Reg8: 1>
==> 0000005b: <LoadConstUInt8>: <Reg8: 1, UInt8: 2>
==> 0000005e: <GetByVal>: <Reg8: 1, Reg8: 6, Reg8: 1>
==> 00000062: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 0, Reg8: 1>
==> 00000067: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1>
==> 0000006c: <StoreToEnvironment>: <Reg8: 3, UInt8: 3, Reg8: 1>
==> 00000070: <LoadConstUInt8>: <Reg8: 1, UInt8: 3>
==> 00000073: <GetByVal>: <Reg8: 1, Reg8: 6, Reg8: 1>
==> 00000077: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 0, Reg8: 1>
==> 0000007c: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1>
==> 00000081: <StoreToEnvironment>: <Reg8: 3, UInt8: 4, Reg8: 1>
==> 00000085: <LoadConstUInt8>: <Reg8: 4, UInt8: 4>
==> 00000088: <GetByVal>: <Reg8: 4, Reg8: 6, Reg8: 4>
==> 0000008c: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 0, Reg8: 4>
==> 00000091: <StoreToEnvironment>: <Reg8: 3, UInt8: 5, Reg8: 4>
==> 00000095: <LoadConstFalse>: <Reg8: 4>
==> 00000097: <StoreNPToEnvironment>: <Reg8: 3, UInt8: 6, Reg8: 4>
==> 0000009b: <NewArray>: <Reg8: 4, UInt16: 0>
==> 0000009f: <StoreToEnvironment>: <Reg8: 3, UInt8: 7, Reg8: 4>
==> 000000a3: <LoadConstUInt8>: <Reg8: 4, UInt8: 5>
==> 000000a6: <GetByVal>: <Reg8: 4, Reg8: 6, Reg8: 4>
==> 000000aa: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 0, Reg8: 4>
==> 000000af: <GetById>: <Reg8: 4, Reg8: 4, UInt8: 3, string_id: 40046>  # String: 'getHowMany5xxToTrack' (Identifier)
==> 000000b5: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 0>
==> 000000b9: <StoreToEnvironment>: <Reg8: 3, UInt8: 8, Reg8: 4>
==> 000000bd: <LoadConstNull>: <Reg8: 4>
==> 000000bf: <StoreNPToEnvironment>: <Reg8: 3, UInt8: 9, Reg8: 4>
==> 000000c3: <GetByIdShort>: <Reg8: 5, Reg8: 1, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
==> 000000c8: <GetByIdShort>: <Reg8: 4, Reg8: 5, UInt8: 5, string_id: 118>  # String: 'create' (Identifier)
==> 000000cd: <NewObject>: <Reg8: 1>
==> 000000cf: <LoadConstInt>: <Reg8: 6, Imm32: 45000>
==> 000000d5: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 36092>  # String: 'timeout' (Identifier)
==> 000000da: <NewObject>: <Reg8: 6>
==> 000000dc: <LoadConstString>: <Reg8: 7, string_id: 5976>  # String: 'application/json' (String)
==> 000000e0: <PutNewOwnById>: <Reg8: 6, Reg8: 7, string_id: 37317>  # String: 'Content-Type' (Identifier)
==> 000000e5: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 44329>  # String: 'headers' (Identifier)
==> 000000ea: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 5, Reg8: 1>
==> 000000ef: <CreateClosure>: <Reg8: 4, Reg8: 3, function_id: 13867>  # Function: [#13867 trackStatus of 51 bytes]: 2 params @ offset 0x004eec6c
==> 000000f4: <StoreToEnvironment>: <Reg8: 3, UInt8: 10, Reg8: 4>
==> 000000f8: <CreateClosure>: <Reg8: 4, Reg8: 3, function_id: 13868>  # Function: [#13868 checkHowMany5xxToTrack of 59 bytes]: 1 params @ offset 0x004eec9f
==> 000000fd: <StoreToEnvironment>: <Reg8: 3, UInt8: 11, Reg8: 4>
==> 00000101: <GetById>: <Reg8: 4, Reg8: 1, UInt8: 6, string_id: 48979>  # String: 'interceptors' (Identifier)
==> 00000107: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 7, string_id: 34488>  # String: 'request' (Identifier)
==> 0000010d: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 8, string_id: 34304>  # String: 'use' (Identifier)
==> 00000113: <CreateClosure>: <Reg8: 4, Reg8: 3, function_id: 13870>  # Function: [#13870  of 37 bytes]: 1 params @ offset 0x004eecf0
==> 00000118: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 0>
==> 0000011c: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 6, Reg8: 4>
==> 00000121: <GetById>: <Reg8: 4, Reg8: 1, UInt8: 6, string_id: 48979>  # String: 'interceptors' (Identifier)
==> 00000127: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 9, string_id: 33750>  # String: 'response' (Identifier)
==> 0000012d: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 8, string_id: 34304>  # String: 'use' (Identifier)
==> 00000133: <CreateClosure>: <Reg8: 4, Reg8: 3, function_id: 13875>  # Function: [#13875  of 37 bytes]: 1 params @ offset 0x004eef90
==> 00000138: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 0>
==> 0000013c: <CreateClosure>: <Reg8: 3, Reg8: 3, function_id: 13880>  # Function: [#13880  of 37 bytes]: 1 params @ offset 0x004ef0b9
==> 00000141: <Call1>: <Reg8: 3, Reg8: 3, Reg8: 0>
==> 00000145: <Call3>: <Reg8: 3, Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 3>
==> 0000014b: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
==> 00000151: <Ret>: <Reg8: 0>
```

### Function 13872 — retained listing (more.txt)

```text
=> [Function #13872 "?anon_0_" of 626 bytes]: 2 params, frame size=21, strict=0, exc handler=1, debug info=0  @ offset 0x004eed1e
  [Exception handlers: [start=0x15, end=0x261, target=0x26a] ]

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 3>
==> 00000004: <JmpTrueLong>: <Addr32: 619, Reg8: 3>  # Address: 0000026f
==> 0000000a: <LoadParam>: <Reg8: 1, UInt8: 1>
==> 0000000d: <LoadConstUndefined>: <Reg8: 5>
==> 0000000f: <LoadConstUndefined>: <Reg8: 2>
==> 00000011: <LoadConstUndefined>: <Reg8: 6>
==> 00000013: <LoadConstUndefined>: <Reg8: 8>
==> 00000015: <Mov>: <Reg8: 10, Reg8: 1>
==> 00000018: <GetEnvironment>: <Reg8: 4, UInt8: 2>
==> 0000001b: <LoadFromEnvironment>: <Reg8: 7, Reg8: 4, UInt8: 0>
==> 0000001f: <LoadFromEnvironment>: <Reg8: 9, Reg8: 4, UInt8: 1>
==> 00000023: <LoadConstUInt8>: <Reg8: 3, UInt8: 6>
==> 00000026: <GetByVal>: <Reg8: 3, Reg8: 9, Reg8: 3>
==> 0000002a: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000002f: <GetById>: <Reg8: 11, Reg8: 3, UInt8: 1, string_id: 54262>  # String: 'updateGuestUrl' (Identifier)
==> 00000035: <GetById>: <Reg8: 3, Reg8: 10, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 0000003b: <Call2>: <Reg8: 3, Reg8: 11, Reg8: 5, Reg8: 3>
==> 00000040: <PutById>: <Reg8: 10, Reg8: 3, UInt8: 1, string_id: 34090>  # String: 'url' (Identifier)
==> 00000046: <LoadConstUInt8>: <Reg8: 3, UInt8: 7>
==> 00000049: <GetByVal>: <Reg8: 3, Reg8: 9, Reg8: 3>
==> 0000004d: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 5, Reg8: 3>
==> 00000052: <GetById>: <Reg8: 7, Reg8: 3, UInt8: 3, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 00000058: <GetById>: <Reg8: 3, Reg8: 7, UInt8: 4, string_id: 47200>  # String: 'getState' (Identifier)
==> 0000005e: <Call1>: <Reg8: 3, Reg8: 3, Reg8: 7>
==> 00000062: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 5, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000068: <Mov>: <Reg8: 2, Reg8: 3>
==> 0000006b: <LoadConstNull>: <Reg8: 10>
==> 0000006d: <JEqual>: <Addr8: 92, Reg8: 3, Reg8: 10>  # Address: 000000c9
==> 00000071: <Mov>: <Reg8: 3, Reg8: 2>
==> 00000074: <GetByIdShort>: <Reg8: 3, Reg8: 3, UInt8: 6, string_id: 178>  # String: 'length' (Identifier)
==> 00000079: <JmpFalse>: <Addr8: 80, Reg8: 3>  # Address: 000000c9
==> 0000007c: <Mov>: <Reg8: 3, Reg8: 1>
==> 0000007f: <JEqual>: <Addr8: 16, Reg8: 3, Reg8: 10>  # Address: 0000008f
==> 00000083: <Mov>: <Reg8: 3, Reg8: 1>
==> 00000086: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 7, string_id: 39078>  # String: 'retry' (Identifier)
==> 0000008c: <JmpTrue>: <Addr8: 61, Reg8: 3>  # Address: 000000c9
==> 0000008f: <Mov>: <Reg8: 3, Reg8: 1>
==> 00000092: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 8, string_id: 44329>  # String: 'headers' (Identifier)
==> 00000098: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 9, string_id: 38151>  # String: 'Authorization' (Identifier)
==> 0000009e: <JmpTrue>: <Addr8: 43, Reg8: 3>  # Address: 000000c9
==> 000000a1: <Mov>: <Reg8: 3, Reg8: 1>
==> 000000a4: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 8, string_id: 44329>  # String: 'headers' (Identifier)
==> 000000aa: <Mov>: <Reg8: 9, Reg8: 2>
==> 000000ad: <GetGlobalObject>: <Reg8: 2>
==> 000000af: <TryGetById>: <Reg8: 2, Reg8: 2, UInt8: 10, string_id: 23>  # String: 'HermesInternal' (Identifier)
==> 000000b5: <GetByIdShort>: <Reg8: 7, Reg8: 2, UInt8: 11, string_id: 107>  # String: 'concat' (Identifier)
==> 000000ba: <LoadConstString>: <Reg8: 2, string_id: 10475>  # String: 'Bearer ' (String)
==> 000000be: <Call2>: <Reg8: 2, Reg8: 7, Reg8: 2, Reg8: 9>
==> 000000c3: <PutById>: <Reg8: 3, Reg8: 2, UInt8: 2, string_id: 38151>  # String: 'Authorization' (Identifier)
==> 000000c9: <LoadFromEnvironment>: <Reg8: 3, Reg8: 4, UInt8: 0>
==> 000000cd: <LoadFromEnvironment>: <Reg8: 2, Reg8: 4, UInt8: 1>
==> 000000d1: <LoadConstUInt8>: <Reg8: 9, UInt8: 8>
==> 000000d4: <GetByVal>: <Reg8: 2, Reg8: 2, Reg8: 9>
==> 000000d8: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 5, Reg8: 2>
==> 000000dd: <GetById>: <Reg8: 3, Reg8: 2, UInt8: 12, string_id: 37600>  # String: 'setCommonHeaders' (Identifier)
==> 000000e3: <Mov>: <Reg8: 2, Reg8: 1>
==> 000000e6: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 5, Reg8: 2>
==> 000000eb: <SaveGenerator>: <Addr8: 4>  # Address: 000000ef
==> 000000ed: <Ret>: <Reg8: 2>
==> 000000ef: <ResumeGenerator>: <Reg8: 2, Reg8: 3>
==> 000000f2: <JmpTrueLong>: <Addr32: 373, Reg8: 3>  # Address: 00000267
==> 000000f8: <Mov>: <Reg8: 3, Reg8: 1>
==> 000000fb: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 00000101: <JmpFalseLong>: <Addr32: 170, Reg8: 3>  # Address: 000001ab
==> 00000107: <Mov>: <Reg8: 3, Reg8: 1>
==> 0000010a: <GetById>: <Reg8: 11, Reg8: 3, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 00000110: <GetByIdShort>: <Reg8: 7, Reg8: 11, UInt8: 13, string_id: 153>  # String: 'includes' (Identifier)
==> 00000115: <LoadConstString>: <Reg8: 3, string_id: 36243>  # String: 'guest' (Identifier)
==> 00000119: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 11, Reg8: 3>
==> 0000011e: <JmpTrue>: <Addr8: 29, Reg8: 3>  # Address: 0000013b
==> 00000121: <Mov>: <Reg8: 3, Reg8: 1>
==> 00000124: <GetById>: <Reg8: 11, Reg8: 3, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 0000012a: <GetByIdShort>: <Reg8: 7, Reg8: 11, UInt8: 13, string_id: 153>  # String: 'includes' (Identifier)
==> 0000012f: <LoadConstString>: <Reg8: 3, string_id: 34736>  # String: 'user' (Identifier)
==> 00000133: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 11, Reg8: 3>
==> 00000138: <JmpFalse>: <Addr8: 115, Reg8: 3>  # Address: 000001ab
==> 0000013b: <LoadFromEnvironment>: <Reg8: 7, Reg8: 4, UInt8: 0>
==> 0000013f: <LoadFromEnvironment>: <Reg8: 3, Reg8: 4, UInt8: 1>
==> 00000143: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 9>
==> 00000147: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000014c: <GetById>: <Reg8: 7, Reg8: 3, UInt8: 14, string_id: 46196>  # String: 'getIdToken' (Identifier)
==> 00000152: <Mov>: <Reg8: 3, Reg8: 1>
==> 00000155: <GetById>: <Reg8: 11, Reg8: 3, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 0000015b: <GetByIdShort>: <Reg8: 9, Reg8: 11, UInt8: 13, string_id: 153>  # String: 'includes' (Identifier)
==> 00000160: <LoadConstString>: <Reg8: 3, string_id: 34736>  # String: 'user' (Identifier)
==> 00000164: <Call2>: <Reg8: 3, Reg8: 9, Reg8: 11, Reg8: 3>
==> 00000169: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 5, Reg8: 3>
==> 0000016e: <SaveGenerator>: <Addr8: 4>  # Address: 00000172
==> 00000170: <Ret>: <Reg8: 3>
==> 00000172: <ResumeGenerator>: <Reg8: 3, Reg8: 7>
==> 00000175: <JmpTrueLong>: <Addr32: 239, Reg8: 7>  # Address: 00000264
==> 0000017b: <Mov>: <Reg8: 6, Reg8: 3>
==> 0000017e: <Neq>: <Reg8: 11, Reg8: 3, Reg8: 10>
==> 00000182: <LoadConstString>: <Reg8: 7, string_id: 33288>  # String: '' (Identifier)
==> 00000186: <Mov>: <Reg8: 9, Reg8: 7>
==> 00000189: <JmpFalse>: <Addr8: 6, Reg8: 11>  # Address: 0000018f
==> 0000018c: <Mov>: <Reg8: 9, Reg8: 6>
==> 0000018f: <Mov>: <Reg8: 8, Reg8: 9>
==> 00000192: <Mov>: <Reg8: 6, Reg8: 1>
==> 00000195: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 8, string_id: 44329>  # String: 'headers' (Identifier)
==> 0000019b: <Neq>: <Reg8: 9, Reg8: 9, Reg8: 10>
==> 0000019f: <JmpFalse>: <Addr8: 6, Reg8: 9>  # Address: 000001a5
==> 000001a2: <Mov>: <Reg8: 7, Reg8: 8>
==> 000001a5: <PutById>: <Reg8: 6, Reg8: 7, UInt8: 3, string_id: 50447>  # String: 'X-Firebase-IdToken' (Identifier)
==> 000001ab: <LoadFromEnvironment>: <Reg8: 7, Reg8: 4, UInt8: 0>
==> 000001af: <LoadFromEnvironment>: <Reg8: 8, Reg8: 4, UInt8: 1>
==> 000001b3: <LoadConstUInt8>: <Reg8: 6, UInt8: 9>
==> 000001b6: <GetByVal>: <Reg8: 6, Reg8: 8, Reg8: 6>
==> 000001ba: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 5, Reg8: 6>
==> 000001bf: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 15, string_id: 46959>  # String: 'setLatestRequestHeaders' (Identifier)
==> 000001c5: <NewObject>: <Reg8: 6>
==> 000001c7: <Mov>: <Reg8: 9, Reg8: 1>
==> 000001ca: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 8, string_id: 44329>  # String: 'headers' (Identifier)
==> 000001d0: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 16, string_id: 37767>  # String: 'X-Firebase-AppCheck' (Identifier)
==> 000001d6: <Mov>: <Reg8: 8, Reg8: 9>
==> 000001d9: <JmpTrue>: <Addr8: 7, Reg8: 9>  # Address: 000001e0
==> 000001dc: <LoadConstString>: <Reg8: 8, string_id: 33288>  # String: '' (Identifier)
==> 000001e0: <PutNewOwnById>: <Reg8: 6, Reg8: 8, string_id: 37767>  # String: 'X-Firebase-AppCheck' (Identifier)
==> 000001e5: <Mov>: <Reg8: 9, Reg8: 1>
==> 000001e8: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 8, string_id: 44329>  # String: 'headers' (Identifier)
==> 000001ee: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 17, string_id: 50447>  # String: 'X-Firebase-IdToken' (Identifier)
==> 000001f4: <Mov>: <Reg8: 8, Reg8: 9>
==> 000001f7: <JmpTrue>: <Addr8: 7, Reg8: 9>  # Address: 000001fe
==> 000001fa: <LoadConstString>: <Reg8: 8, string_id: 33288>  # String: '' (Identifier)
==> 000001fe: <PutNewOwnById>: <Reg8: 6, Reg8: 8, string_id: 50447>  # String: 'X-Firebase-IdToken' (Identifier)
==> 00000203: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 5, Reg8: 6>
==> 00000208: <LoadFromEnvironment>: <Reg8: 4, Reg8: 4, UInt8: 3>
==> 0000020c: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 18, string_id: 122>  # String: 'default' (Identifier)
==> 00000211: <Call1>: <Reg8: 8, Reg8: 4, Reg8: 5>
==> 00000215: <GetById>: <Reg8: 7, Reg8: 8, UInt8: 19, string_id: 42086>  # String: 'newHttpMetric' (Identifier)
==> 0000021b: <Mov>: <Reg8: 4, Reg8: 1>
==> 0000021e: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 2, string_id: 34090>  # String: 'url' (Identifier)
==> 00000224: <GetById>: <Reg8: 9, Reg8: 4, UInt8: 20, string_id: 35456>  # String: 'method' (Identifier)
==> 0000022a: <GetById>: <Reg8: 5, Reg8: 9, UInt8: 21, string_id: 33696>  # String: 'toUpperCase' (Identifier)
==> 00000230: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 9>
==> 00000234: <Call3>: <Reg8: 6, Reg8: 7, Reg8: 8, Reg8: 6, Reg8: 5>
==> 0000023a: <NewObject>: <Reg8: 5>
==> 0000023c: <PutNewOwnById>: <Reg8: 5, Reg8: 6, string_id: 43246>  # String: 'httpMetric' (Identifier)
==> 00000241: <PutById>: <Reg8: 4, Reg8: 5, UInt8: 4, string_id: 47186>  # String: 'metadata' (Identifier)
==> 00000247: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 22, string_id: 228>  # String: 'start' (Identifier)
==> 0000024c: <Call1>: <Reg8: 7, Reg8: 5, Reg8: 6>
==> 00000250: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 23, string_id: 238>  # String: 'then' (Identifier)
==> 00000255: <CreateEnvironment>: <Reg8: 5>
==> 00000257: <CreateClosure>: <Reg8: 5, Reg8: 5, function_id: 13873>  # Function: [#13873  of 4 bytes]: 1 params @ offset 0x00365e8e
==> 0000025c: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 7, Reg8: 5>
==> 00000261: <CompleteGenerator>: <>
==> 00000262: <Ret>: <Reg8: 4>
==> 00000264: <CompleteGenerator>: <>
==> 00000265: <Ret>: <Reg8: 3>
==> 00000267: <CompleteGenerator>: <>
==> 00000268: <Ret>: <Reg8: 2>
==> 0000026a: <Catch>: <Reg8: 2>
==> 0000026c: <CompleteGenerator>: <>
==> 0000026d: <Ret>: <Reg8: 1>
==> 0000026f: <CompleteGenerator>: <>
==> 00000270: <Ret>: <Reg8: 0>
```

### Function 12048 — retained listing (more.txt)

```text
=> [Function #12048 "AuthContextProvider" of 668 bytes]: 2 params, frame size=28, strict=0, exc handler=0, debug info=0  @ offset 0x004c8a1d

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 6>
==> 00000002: <LoadParam>: <Reg8: 0, UInt8: 1>
==> 00000005: <GetByIdShort>: <Reg8: 1, Reg8: 0, UInt8: 1, string_id: 108>  # String: 'config' (Identifier)
==> 0000000a: <StoreToEnvironment>: <Reg8: 6, UInt8: 0, Reg8: 1>
==> 0000000e: <GetByIdShort>: <Reg8: 4, Reg8: 0, UInt8: 2, string_id: 98>  # String: 'children' (Identifier)
==> 00000013: <GetEnvironment>: <Reg8: 0, UInt8: 0>
==> 00000016: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 7>
==> 0000001a: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 3, string_id: 249>  # String: 'useRef' (Identifier)
==> 0000001f: <LoadConstUndefined>: <Reg8: 3>
==> 00000021: <Call1>: <Reg8: 17, Reg8: 1, Reg8: 3>
==> 00000025: <StoreToEnvironment>: <Reg8: 6, UInt8: 1, Reg8: 17>
==> 00000029: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 3, string_id: 249>  # String: 'useRef' (Identifier)
==> 0000002e: <LoadConstFalse>: <Reg8: 16>
==> 00000030: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 3, Reg8: 16>
==> 00000035: <StoreToEnvironment>: <Reg8: 6, UInt8: 2, Reg8: 1>
==> 00000039: <GetByIdShort>: <Reg8: 2, Reg8: 5, UInt8: 4, string_id: 246>  # String: 'useContext' (Identifier)
==> 0000003e: <LoadFromEnvironment>: <Reg8: 8, Reg8: 0, UInt8: 0>
==> 00000042: <LoadFromEnvironment>: <Reg8: 9, Reg8: 0, UInt8: 1>
==> 00000046: <LoadConstUInt8>: <Reg8: 1, UInt8: 11>
==> 00000049: <GetByVal>: <Reg8: 1, Reg8: 9, Reg8: 1>
==> 0000004d: <Call2>: <Reg8: 1, Reg8: 8, Reg8: 3, Reg8: 1>
==> 00000052: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 5, string_id: 47377>  # String: 'LocationContext' (Identifier)
==> 00000058: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
==> 0000005d: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 6, string_id: 37611>  # String: 'setUnmountOnBlurExplore' (Identifier)
==> 00000063: <StoreToEnvironment>: <Reg8: 6, UInt8: 3, Reg8: 1>
==> 00000067: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 7, string_id: 250>  # String: 'useState' (Identifier)
==> 0000006c: <Call1>: <Reg8: 7, Reg8: 1, Reg8: 3>
==> 00000070: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 2>
==> 00000074: <GetByIdShort>: <Reg8: 2, Reg8: 1, UInt8: 8, string_id: 122>  # String: 'default' (Identifier)
==> 00000079: <LoadConstUInt8>: <Reg8: 14, UInt8: 2>
==> 0000007c: <Call3>: <Reg8: 11, Reg8: 2, Reg8: 3, Reg8: 7, Reg8: 14>
==> 00000082: <LoadConstZero>: <Reg8: 10>
==> 00000084: <GetByVal>: <Reg8: 2, Reg8: 11, Reg8: 10>
==> 00000088: <LoadConstUInt8>: <Reg8: 7, UInt8: 1>
==> 0000008b: <GetByVal>: <Reg8: 11, Reg8: 11, Reg8: 7>
==> 0000008f: <StoreToEnvironment>: <Reg8: 6, UInt8: 4, Reg8: 11>
==> 00000093: <GetByIdShort>: <Reg8: 11, Reg8: 5, UInt8: 7, string_id: 250>  # String: 'useState' (Identifier)
==> 00000098: <Call1>: <Reg8: 12, Reg8: 11, Reg8: 3>
==> 0000009c: <GetByIdShort>: <Reg8: 11, Reg8: 1, UInt8: 8, string_id: 122>  # String: 'default' (Identifier)
==> 000000a1: <Call3>: <Reg8: 11, Reg8: 11, Reg8: 3, Reg8: 12, Reg8: 14>
==> 000000a7: <GetByVal>: <Reg8: 13, Reg8: 11, Reg8: 10>
==> 000000ab: <GetByVal>: <Reg8: 11, Reg8: 11, Reg8: 7>
==> 000000af: <StoreToEnvironment>: <Reg8: 6, UInt8: 5, Reg8: 11>
==> 000000b3: <GetByIdShort>: <Reg8: 12, Reg8: 5, UInt8: 7, string_id: 250>  # String: 'useState' (Identifier)
==> 000000b8: <NewObject>: <Reg8: 11>
==> 000000ba: <Call2>: <Reg8: 12, Reg8: 12, Reg8: 3, Reg8: 11>
==> 000000bf: <GetByIdShort>: <Reg8: 11, Reg8: 1, UInt8: 8, string_id: 122>  # String: 'default' (Identifier)
==> 000000c4: <Call3>: <Reg8: 11, Reg8: 11, Reg8: 3, Reg8: 12, Reg8: 14>
==> 000000ca: <GetByVal>: <Reg8: 12, Reg8: 11, Reg8: 10>
==> 000000ce: <GetByVal>: <Reg8: 11, Reg8: 11, Reg8: 7>
==> 000000d2: <StoreToEnvironment>: <Reg8: 6, UInt8: 6, Reg8: 11>
==> 000000d6: <GetByIdShort>: <Reg8: 11, Reg8: 5, UInt8: 7, string_id: 250>  # String: 'useState' (Identifier)
==> 000000db: <Call2>: <Reg8: 11, Reg8: 11, Reg8: 3, Reg8: 16>
==> 000000e0: <GetByIdShort>: <Reg8: 1, Reg8: 1, UInt8: 8, string_id: 122>  # String: 'default' (Identifier)
==> 000000e5: <Call3>: <Reg8: 1, Reg8: 1, Reg8: 3, Reg8: 11, Reg8: 14>
==> 000000eb: <GetByVal>: <Reg8: 11, Reg8: 1, Reg8: 10>
==> 000000ef: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 7>
==> 000000f3: <StoreToEnvironment>: <Reg8: 6, UInt8: 7, Reg8: 1>
==> 000000f7: <LoadConstUInt8>: <Reg8: 7, UInt8: 12>
==> 000000fa: <GetByVal>: <Reg8: 1, Reg8: 9, Reg8: 7>
==> 000000fe: <Call2>: <Reg8: 1, Reg8: 8, Reg8: 3, Reg8: 1>
==> 00000103: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 9, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 00000109: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
==> 0000010d: <GetById>: <Reg8: 10, Reg8: 1, UInt8: 10, string_id: 37248>  # String: 'setTokens' (Identifier)
==> 00000113: <StoreToEnvironment>: <Reg8: 6, UInt8: 8, Reg8: 10>
==> 00000117: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 11, string_id: 33358>  # String: 'setUser' (Identifier)
==> 0000011d: <StoreToEnvironment>: <Reg8: 6, UInt8: 9, Reg8: 1>
==> 00000121: <GetByVal>: <Reg8: 1, Reg8: 9, Reg8: 7>
==> 00000125: <Call2>: <Reg8: 1, Reg8: 8, Reg8: 3, Reg8: 1>
==> 0000012a: <GetById>: <Reg8: 14, Reg8: 1, UInt8: 9, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 00000130: <LoadConstUInt8>: <Reg8: 1, UInt8: 13>
==> 00000133: <GetByVal>: <Reg8: 1, Reg8: 9, Reg8: 1>
==> 00000137: <Call2>: <Reg8: 1, Reg8: 8, Reg8: 3, Reg8: 1>
==> 0000013c: <GetById>: <Reg8: 10, Reg8: 1, UInt8: 12, string_id: 33299>  # String: 'shallow' (Identifier)
==> 00000142: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12049>  # Function: [#12049  of 11 bytes]: 2 params @ offset 0x004c8cb9
==> 00000147: <Call3>: <Reg8: 1, Reg8: 14, Reg8: 3, Reg8: 1, Reg8: 10>
==> 0000014d: <GetByVal>: <Reg8: 7, Reg8: 9, Reg8: 7>
==> 00000151: <Call2>: <Reg8: 7, Reg8: 8, Reg8: 3, Reg8: 7>
==> 00000156: <GetById>: <Reg8: 8, Reg8: 7, UInt8: 9, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 0000015c: <GetById>: <Reg8: 7, Reg8: 8, UInt8: 13, string_id: 47200>  # String: 'getState' (Identifier)
==> 00000162: <Call1>: <Reg8: 7, Reg8: 7, Reg8: 8>
==> 00000166: <GetById>: <Reg8: 7, Reg8: 7, UInt8: 14, string_id: 51993>  # String: 'clearAndLogout' (Identifier)
==> 0000016c: <StoreToEnvironment>: <Reg8: 6, UInt8: 10, Reg8: 7>
==> 00000170: <CreateClosure>: <Reg8: 7, Reg8: 6, function_id: 12050>  # Function: [#12050  of 37 bytes]: 1 params @ offset 0x004c8cc4
==> 00000175: <Call1>: <Reg8: 10, Reg8: 7, Reg8: 3>
==> 00000179: <GetByIdShort>: <Reg8: 7, Reg8: 5, UInt8: 15, string_id: 247>  # String: 'useEffect' (Identifier)
==> 0000017e: <NewArray>: <Reg8: 5, UInt16: 1>
==> 00000182: <PutOwnByIndex>: <Reg8: 5, Reg8: 1, UInt8: 0>
==> 00000186: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12054>  # Function: [#12054  of 15 bytes]: 1 params @ offset 0x004c8e7f
==> 0000018b: <Call3>: <Reg8: 1, Reg8: 7, Reg8: 3, Reg8: 1, Reg8: 5>
==> 00000191: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12055>  # Function: [#12055  of 37 bytes]: 1 params @ offset 0x004c8e8e
==> 00000196: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
==> 0000019a: <StoreToEnvironment>: <Reg8: 6, UInt8: 11, Reg8: 1>
==> 0000019e: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12059>  # Function: [#12059  of 37 bytes]: 1 params @ offset 0x004c8f60
==> 000001a3: <Call1>: <Reg8: 7, Reg8: 1, Reg8: 3>
==> 000001a7: <StoreToEnvironment>: <Reg8: 6, UInt8: 12, Reg8: 7>
==> 000001ab: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12065>  # Function: [#12065  of 37 bytes]: 1 params @ offset 0x004c910d
==> 000001b0: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
==> 000001b4: <StoreToEnvironment>: <Reg8: 6, UInt8: 13, Reg8: 1>
==> 000001b8: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12072>  # Function: [#12072  of 37 bytes]: 1 params @ offset 0x004c92f9
==> 000001bd: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
==> 000001c1: <StoreToEnvironment>: <Reg8: 6, UInt8: 14, Reg8: 1>
==> 000001c5: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12076>  # Function: [#12076  of 37 bytes]: 1 params @ offset 0x004c9352
==> 000001ca: <Call1>: <Reg8: 9, Reg8: 1, Reg8: 3>
==> 000001ce: <StoreToEnvironment>: <Reg8: 6, UInt8: 15, Reg8: 9>
==> 000001d2: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12080>  # Function: [#12080  of 37 bytes]: 1 params @ offset 0x004c93e0
==> 000001d7: <Call1>: <Reg8: 8, Reg8: 1, Reg8: 3>
==> 000001db: <StoreToEnvironment>: <Reg8: 6, UInt8: 16, Reg8: 8>
==> 000001df: <CreateClosure>: <Reg8: 15, Reg8: 6, function_id: 12084>  # Function: [#12084 authenticate of 20 bytes]: 2 params @ offset 0x004c94aa
==> 000001e4: <StoreToEnvironment>: <Reg8: 6, UInt8: 17, Reg8: 15>
==> 000001e8: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12085>  # Function: [#12085  of 37 bytes]: 1 params @ offset 0x004c94be
==> 000001ed: <Call1>: <Reg8: 14, Reg8: 1, Reg8: 3>
==> 000001f1: <StoreToEnvironment>: <Reg8: 6, UInt8: 18, Reg8: 14>
==> 000001f5: <CreateClosure>: <Reg8: 1, Reg8: 6, function_id: 12089>  # Function: [#12089  of 37 bytes]: 1 params @ offset 0x004c9513
==> 000001fa: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
==> 000001fe: <StoreToEnvironment>: <Reg8: 6, UInt8: 19, Reg8: 1>
==> 00000202: <NewObject>: <Reg8: 5>
==> 00000204: <PutNewOwnById>: <Reg8: 5, Reg8: 17, string_id: 45654>  # String: 'tokenRef' (Identifier)
==> 00000209: <GetByIdShort>: <Reg8: 17, Reg8: 17, UInt8: 16, string_id: 105>  # String: 'current' (Identifier)
==> 0000020e: <JmpFalse>: <Addr8: 5, Reg8: 17>  # Address: 00000213
==> 00000211: <LoadConstTrue>: <Reg8: 16>
==> 00000213: <PutNewOwnById>: <Reg8: 5, Reg8: 16, string_id: 53328>  # String: 'isAuthenticated' (Identifier)
==> 00000218: <PutNewOwnById>: <Reg8: 5, Reg8: 15, string_id: 42507>  # String: 'authenticate' (Identifier)
==> 0000021d: <PutNewOwnById>: <Reg8: 5, Reg8: 14, string_id: 34834>  # String: 'logout' (Identifier)
==> 00000222: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 54373>  # String: 'userId' (Identifier)
==> 00000227: <CreateClosure>: <Reg8: 13, Reg8: 6, function_id: 12093>  # Function: [#12093 setUserId of 19 bytes]: 2 params @ offset 0x004c957d
==> 0000022c: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 33359>  # String: 'setUserId' (Identifier)
==> 00000231: <PutNewOwnById>: <Reg8: 5, Reg8: 12, string_id: 42703>  # String: 'tokenDetails' (Identifier)
==> 00000236: <CreateClosure>: <Reg8: 12, Reg8: 6, function_id: 12094>  # Function: [#12094 setTokenDetails of 19 bytes]: 2 params @ offset 0x004c9590
==> 0000023b: <PutNewOwnById>: <Reg8: 5, Reg8: 12, string_id: 48184>  # String: 'setTokenDetails' (Identifier)
==> 00000240: <PutNewOwnById>: <Reg8: 5, Reg8: 11, string_id: 49623>  # String: 'guestInfoPopup' (Identifier)
==> 00000245: <CreateClosure>: <Reg8: 11, Reg8: 6, function_id: 12095>  # Function: [#12095 setGuestInfoPopup of 19 bytes]: 2 params @ offset 0x004c95a3
==> 0000024a: <PutNewOwnById>: <Reg8: 5, Reg8: 11, string_id: 35191>  # String: 'setGuestInfoPopup' (Identifier)
==> 0000024f: <PutNewOwnById>: <Reg8: 5, Reg8: 10, string_id: 35119>  # String: 'signInMethod' (Identifier)
==> 00000254: <PutNewOwnById>: <Reg8: 5, Reg8: 9, string_id: 43845>  # String: 'logoutOnTokenExpire' (Identifier)
==> 00000259: <PutNewOwnById>: <Reg8: 5, Reg8: 8, string_id: 44042>  # String: 'fetchUserProfile' (Identifier)
==> 0000025e: <PutNewOwnById>: <Reg8: 5, Reg8: 7, string_id: 42476>  # String: 'getToken' (Identifier)
==> 00000263: <CreateClosure>: <Reg8: 6, Reg8: 6, function_id: 12096>  # Function: [#12096 setUpdatedToken of 19 bytes]: 2 params @ offset 0x004c95b6
==> 00000268: <PutNewOwnById>: <Reg8: 5, Reg8: 6, string_id: 48114>  # String: 'setUpdatedToken' (Identifier)
==> 0000026d: <PutNewOwnById>: <Reg8: 5, Reg8: 2, string_id: 54281>  # String: 'updatedToken' (Identifier)
==> 00000272: <PutNewOwnById>: <Reg8: 5, Reg8: 1, string_id: 51452>  # String: 'logoutAnonymousUser' (Identifier)
==> 00000277: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 10>
==> 0000027b: <GetByIdShort>: <Reg8: 2, Reg8: 1, UInt8: 17, string_id: 168>  # String: 'jsx' (Identifier)
==> 00000280: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 11>
==> 00000284: <GetById>: <Reg8: 1, Reg8: 0, UInt8: 18, string_id: 35509>  # String: 'Provider' (Identifier)
==> 0000028a: <NewObject>: <Reg8: 0>
==> 0000028c: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 5, string_id: 252>  # String: 'value' (Identifier)
==> 00000290: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
==> 00000294: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
==> 0000029a: <Ret>: <Reg8: 0>
```

### Function 12052 — retained listing (more.txt)

```text
=> [Function #12052 "?anon_0_" of 397 bytes]: 3 params, frame size=24, strict=0, exc handler=1, debug info=0  @ offset 0x004c8cf2
  [Exception handlers: [start=0x18, end=0x17d, target=0x186] ]

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
==> 00000004: <JmpTrueLong>: <Addr32: 390, Reg8: 1>  # Address: 0000018a
==> 0000000a: <LoadParam>: <Reg8: 2, UInt8: 1>
==> 0000000d: <LoadParam>: <Reg8: 13, UInt8: 2>
==> 00000010: <LoadConstUndefined>: <Reg8: 6>
==> 00000012: <LoadConstUndefined>: <Reg8: 3>
==> 00000014: <LoadConstUndefined>: <Reg8: 10>
==> 00000016: <LoadConstUndefined>: <Reg8: 7>
==> 00000018: <GetEnvironment>: <Reg8: 1, UInt8: 3>
==> 0000001b: <LoadFromEnvironment>: <Reg8: 4, Reg8: 1, UInt8: 0>
==> 0000001f: <LoadFromEnvironment>: <Reg8: 5, Reg8: 1, UInt8: 1>
==> 00000023: <LoadConstUInt8>: <Reg8: 1, UInt8: 14>
==> 00000026: <GetByVal>: <Reg8: 1, Reg8: 5, Reg8: 1>
==> 0000002a: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 6, Reg8: 1>
==> 0000002f: <GetById>: <Reg8: 5, Reg8: 1, UInt8: 1, string_id: 38913>  # String: 'authorize' (Identifier)
==> 00000035: <GetGlobalObject>: <Reg8: 1>
==> 00000037: <TryGetById>: <Reg8: 12, Reg8: 1, UInt8: 2, string_id: 28>  # String: 'Object' (Identifier)
==> 0000003d: <GetByIdShort>: <Reg8: 11, Reg8: 12, UInt8: 3, string_id: 80>  # String: 'assign' (Identifier)
==> 00000042: <GetEnvironment>: <Reg8: 4, UInt8: 2>
==> 00000045: <LoadFromEnvironment>: <Reg8: 9, Reg8: 4, UInt8: 0>
==> 00000049: <NewObject>: <Reg8: 8>
==> 0000004b: <NewObjectWithBuffer>: <Reg8: 1, UInt16: 3, UInt16: 3, UInt16: 26847, UInt16: 40968>  # Object: {'display': 'page', 'login_hint': null, 'prompt': 'login'}
==> 00000055: <PutById>: <Reg8: 1, Reg8: 13, UInt8: 1, string_id: 37169>  # String: 'login_hint' (Identifier)
==> 0000005b: <PutNewOwnById>: <Reg8: 8, Reg8: 1, string_id: 51416>  # String: 'additionalParameters' (Identifier)
==> 00000060: <LoadConstTrue>: <Reg8: 1>
==> 00000062: <PutNewOwnById>: <Reg8: 8, Reg8: 1, string_id: 34186>  # String: 'iosPrefersEphemeralSession' (Identifier)
==> 00000067: <NewObject>: <Reg8: 1>
==> 00000069: <Call4>: <Reg8: 1, Reg8: 11, Reg8: 12, Reg8: 1, Reg8: 9, Reg8: 8>
==> 00000070: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 6, Reg8: 1>
==> 00000075: <SaveGenerator>: <Addr8: 4>  # Address: 00000079
==> 00000077: <Ret>: <Reg8: 1>
==> 00000079: <ResumeGenerator>: <Reg8: 1, Reg8: 5>
==> 0000007c: <JmpTrueLong>: <Addr32: 263, Reg8: 5>  # Address: 00000183
==> 00000082: <Mov>: <Reg8: 3, Reg8: 1>
==> 00000085: <LoadConstNull>: <Reg8: 8>
==> 00000087: <JEqualLong>: <Addr32: 246, Reg8: 1, Reg8: 8>  # Address: 0000017d
==> 0000008e: <Mov>: <Reg8: 5, Reg8: 3>
==> 00000091: <GetById>: <Reg8: 5, Reg8: 5, UInt8: 4, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000097: <JmpFalseLong>: <Addr32: 230, Reg8: 5>  # Address: 0000017d
==> 0000009d: <JmpFalseLong>: <Addr32: 224, Reg8: 2>  # Address: 0000017d
==> 000000a3: <LoadFromEnvironment>: <Reg8: 11, Reg8: 4, UInt8: 8>
==> 000000a7: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000aa: <Eq>: <Reg8: 2, Reg8: 2, Reg8: 8>
==> 000000ae: <LoadConstUndefined>: <Reg8: 9>
==> 000000b0: <JmpTrue>: <Addr8: 12, Reg8: 2>  # Address: 000000bc
==> 000000b3: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000b6: <GetById>: <Reg8: 9, Reg8: 2, UInt8: 5, string_id: 50109>  # String: 'idToken' (Identifier)
==> 000000bc: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000bf: <Eq>: <Reg8: 2, Reg8: 2, Reg8: 8>
==> 000000c3: <LoadConstUndefined>: <Reg8: 5>
==> 000000c5: <JmpTrue>: <Addr8: 12, Reg8: 2>  # Address: 000000d1
==> 000000c8: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000cb: <GetById>: <Reg8: 5, Reg8: 2, UInt8: 4, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 000000d1: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000d4: <Eq>: <Reg8: 12, Reg8: 2, Reg8: 8>
==> 000000d8: <LoadConstUndefined>: <Reg8: 2>
==> 000000da: <JmpTrue>: <Addr8: 12, Reg8: 12>  # Address: 000000e6
==> 000000dd: <Mov>: <Reg8: 12, Reg8: 3>
==> 000000e0: <GetById>: <Reg8: 2, Reg8: 12, UInt8: 6, string_id: 47335>  # String: 'refreshToken' (Identifier)
==> 000000e6: <Call4>: <Reg8: 2, Reg8: 11, Reg8: 6, Reg8: 9, Reg8: 5, Reg8: 2>
==> 000000ed: <LoadFromEnvironment>: <Reg8: 5, Reg8: 4, UInt8: 1>
==> 000000f1: <Mov>: <Reg8: 2, Reg8: 3>
==> 000000f4: <Eq>: <Reg8: 9, Reg8: 2, Reg8: 8>
==> 000000f8: <LoadConstUndefined>: <Reg8: 2>
==> 000000fa: <JmpTrue>: <Addr8: 12, Reg8: 9>  # Address: 00000106
==> 000000fd: <Mov>: <Reg8: 9, Reg8: 3>
==> 00000100: <GetById>: <Reg8: 2, Reg8: 9, UInt8: 4, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000106: <PutById>: <Reg8: 5, Reg8: 2, UInt8: 2, string_id: 105>  # String: 'current' (Identifier)
==> 0000010c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 4, UInt8: 16>
==> 00000110: <Mov>: <Reg8: 2, Reg8: 3>
==> 00000113: <Eq>: <Reg8: 9, Reg8: 2, Reg8: 8>
==> 00000117: <LoadConstUndefined>: <Reg8: 2>
==> 00000119: <JmpTrue>: <Addr8: 12, Reg8: 9>  # Address: 00000125
==> 0000011c: <Mov>: <Reg8: 9, Reg8: 3>
==> 0000011f: <GetById>: <Reg8: 2, Reg8: 9, UInt8: 4, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000125: <Call2>: <Reg8: 2, Reg8: 5, Reg8: 6, Reg8: 2>
==> 0000012a: <SaveGenerator>: <Addr8: 4>  # Address: 0000012e
==> 0000012c: <Ret>: <Reg8: 2>
==> 0000012e: <ResumeGenerator>: <Reg8: 2, Reg8: 5>
==> 00000131: <JmpTrue>: <Addr8: 79, Reg8: 5>  # Address: 00000180
==> 00000134: <Mov>: <Reg8: 7, Reg8: 2>
==> 00000137: <LoadFromEnvironment>: <Reg8: 9, Reg8: 4, UInt8: 5>
==> 0000013b: <Eq>: <Reg8: 11, Reg8: 2, Reg8: 8>
==> 0000013f: <LoadConstUndefined>: <Reg8: 5>
==> 00000141: <JmpTrue>: <Addr8: 29, Reg8: 11>  # Address: 0000015e
==> 00000144: <Mov>: <Reg8: 11, Reg8: 7>
==> 00000147: <GetByIdShort>: <Reg8: 11, Reg8: 11, UInt8: 7, string_id: 121>  # String: 'data' (Identifier)
==> 0000014c: <Mov>: <Reg8: 10, Reg8: 11>
==> 0000014f: <Eq>: <Reg8: 11, Reg8: 11, Reg8: 8>
==> 00000153: <LoadConstUndefined>: <Reg8: 5>
==> 00000155: <JmpTrue>: <Addr8: 9, Reg8: 11>  # Address: 0000015e
==> 00000158: <GetById>: <Reg8: 5, Reg8: 10, UInt8: 8, string_id: 49648>  # String: 'blink_uuid' (Identifier)
==> 0000015e: <Call2>: <Reg8: 5, Reg8: 9, Reg8: 6, Reg8: 5>
==> 00000163: <LoadFromEnvironment>: <Reg8: 5, Reg8: 4, UInt8: 9>
==> 00000167: <Mov>: <Reg8: 4, Reg8: 7>
==> 0000016a: <Eq>: <Reg8: 8, Reg8: 4, Reg8: 8>
==> 0000016e: <LoadConstUndefined>: <Reg8: 4>
==> 00000170: <JmpTrue>: <Addr8: 8, Reg8: 8>  # Address: 00000178
==> 00000173: <GetByIdShort>: <Reg8: 4, Reg8: 7, UInt8: 7, string_id: 121>  # String: 'data' (Identifier)
==> 00000178: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 6, Reg8: 4>
==> 0000017d: <CompleteGenerator>: <>
==> 0000017e: <Ret>: <Reg8: 3>
==> 00000180: <CompleteGenerator>: <>
==> 00000181: <Ret>: <Reg8: 2>
==> 00000183: <CompleteGenerator>: <>
==> 00000184: <Ret>: <Reg8: 1>
==> 00000186: <Catch>: <Reg8: 1>
==> 00000188: <Throw>: <Reg8: 1>
==> 0000018a: <CompleteGenerator>: <>
==> 0000018b: <Ret>: <Reg8: 0>
```

### Function 13203 — retained listing (more.txt)

```text
=> [Function #13203 "" of 171 bytes]: 8 params, frame size=20, strict=0, exc handler=0, debug info=0  @ offset 0x004e1404

Bytecode listing:

==> 00000000: <CreateEnvironment>: <Reg8: 1>
==> 00000002: <LoadParam>: <Reg8: 7, UInt8: 2>
==> 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
==> 00000008: <LoadParam>: <Reg8: 8, UInt8: 7>
==> 0000000b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 7>
==> 0000000f: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 8>
==> 00000013: <GetGlobalObject>: <Reg8: 0>
==> 00000015: <TryGetById>: <Reg8: 5, Reg8: 0, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
==> 0000001b: <GetByIdShort>: <Reg8: 4, Reg8: 5, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
==> 00000020: <NewObject>: <Reg8: 3>
==> 00000022: <LoadConstTrue>: <Reg8: 0>
==> 00000024: <PutNewOwnByIdShort>: <Reg8: 3, Reg8: 0, string_id: 252>  # String: 'value' (Identifier)
==> 00000028: <LoadConstString>: <Reg8: 0, string_id: 60>  # String: '__esModule' (Identifier)
==> 0000002c: <Call4>: <Reg8: 0, Reg8: 4, Reg8: 5, Reg8: 2, Reg8: 0, Reg8: 3>
==> 00000033: <LoadConstUndefined>: <Reg8: 0>
==> 00000035: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 0000003b: <LoadConstZero>: <Reg8: 3>
==> 0000003d: <GetByVal>: <Reg8: 3, Reg8: 8, Reg8: 3>
==> 00000041: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 0, Reg8: 3>
==> 00000046: <GetByIdShort>: <Reg8: 3, Reg8: 3, UInt8: 3, string_id: 118>  # String: 'create' (Identifier)
==> 0000004b: <Call1>: <Reg8: 3, Reg8: 3, Reg8: 0>
==> 0000004f: <LoadConstUInt8>: <Reg8: 6, UInt8: 1>
==> 00000052: <GetByVal>: <Reg8: 4, Reg8: 8, Reg8: 6>
==> 00000056: <Call2>: <Reg8: 4, Reg8: 7, Reg8: 0, Reg8: 4>
==> 0000005b: <GetById>: <Reg8: 5, Reg8: 4, UInt8: 4, string_id: 47928>  # String: 'persist' (Identifier)
==> 00000061: <NewObject>: <Reg8: 4>
==> 00000063: <LoadConstString>: <Reg8: 9, string_id: 2295>  # String: 'auth-storage' (String)
==> 00000067: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 9, string_id: 193>  # String: 'name' (Identifier)
==> 0000006b: <GetByVal>: <Reg8: 6, Reg8: 8, Reg8: 6>
==> 0000006f: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 0, Reg8: 6>
==> 00000074: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 5, string_id: 48121>  # String: 'createJSONStorage' (Identifier)
==> 0000007a: <CreateClosure>: <Reg8: 6, Reg8: 1, function_id: 13209>  # Function: [#13209  of 33 bytes]: 1 params @ offset 0x004e1585
==> 0000007f: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 0, Reg8: 6>
==> 00000084: <PutNewOwnById>: <Reg8: 4, Reg8: 6, string_id: 41530>  # String: 'storage' (Identifier)
==> 00000089: <CreateClosure>: <Reg8: 6, Reg8: 1, function_id: 13210>  # Function: [#13210 partialize of 51 bytes]: 2 params @ offset 0x004e15a6
==> 0000008e: <PutNewOwnById>: <Reg8: 4, Reg8: 6, string_id: 53868>  # String: 'partialize' (Identifier)
==> 00000093: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 13204>  # Function: [#13204  of 61 bytes]: 2 params @ offset 0x004e14af
==> 00000098: <Call3>: <Reg8: 1, Reg8: 5, Reg8: 0, Reg8: 1, Reg8: 4>
==> 0000009e: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 0, Reg8: 1>
==> 000000a3: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 41010>  # String: 'useAuthStore' (Identifier)
==> 000000a9: <Ret>: <Reg8: 0>
```

### Function 13205 — retained listing (more.txt)

```text
=> [Function #13205 "setTokens" of 42 bytes]: 4 params, frame size=11, strict=0, exc handler=0, debug info=0  @ offset 0x004e14ec

Bytecode listing:

==> 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
==> 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
==> 00000007: <NewObject>: <Reg8: 1>
==> 00000009: <LoadParam>: <Reg8: 0, UInt8: 1>
==> 0000000c: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 50109>  # String: 'idToken' (Identifier)
==> 00000011: <LoadParam>: <Reg8: 0, UInt8: 2>
==> 00000014: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000019: <LoadParam>: <Reg8: 0, UInt8: 3>
==> 0000001c: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 47335>  # String: 'refreshToken' (Identifier)
==> 00000021: <LoadConstUndefined>: <Reg8: 0>
==> 00000023: <Call2>: <Reg8: 0, Reg8: 2, Reg8: 0, Reg8: 1>
==> 00000028: <Ret>: <Reg8: 0>
```

### Function 13447 — retained listing (more.txt)

```text
=> [Function #13447 "refresh" of 336 bytes]: 3 params, frame size=26, strict=0, exc handler=0, debug info=0  @ offset 0x004e6159

Bytecode listing:

==> 00000000: <LoadParam>: <Reg8: 0, UInt8: 1>
==> 00000003: <GetById>: <Reg8: 15, Reg8: 0, UInt8: 1, string_id: 36481>  # String: 'issuer' (Identifier)
==> 00000009: <GetById>: <Reg8: 14, Reg8: 0, UInt8: 2, string_id: 39731>  # String: 'redirectUrl' (Identifier)
==> 0000000f: <GetById>: <Reg8: 13, Reg8: 0, UInt8: 3, string_id: 39165>  # String: 'clientId' (Identifier)
==> 00000015: <GetById>: <Reg8: 12, Reg8: 0, UInt8: 4, string_id: 39077>  # String: 'clientSecret' (Identifier)
==> 0000001b: <GetById>: <Reg8: 10, Reg8: 0, UInt8: 5, string_id: 50056>  # String: 'scopes' (Identifier)
==> 00000021: <GetById>: <Reg8: 8, Reg8: 0, UInt8: 6, string_id: 51416>  # String: 'additionalParameters' (Identifier)
==> 00000027: <LoadConstUndefined>: <Reg8: 2>
==> 00000029: <JStrictNotEqual>: <Addr8: 6, Reg8: 8, Reg8: 2>  # Address: 0000002f
==> 0000002d: <NewObject>: <Reg8: 8>
==> 0000002f: <GetById>: <Reg8: 1, Reg8: 0, UInt8: 7, string_id: 38339>  # String: 'serviceConfiguration' (Identifier)
==> 00000035: <GetById>: <Reg8: 3, Reg8: 0, UInt8: 8, string_id: 44375>  # String: 'clientAuthMethod' (Identifier)
==> 0000003b: <LoadConstString>: <Reg8: 7, string_id: 6726>  # String: 'basic' (String)
==> 0000003f: <JStrictEqual>: <Addr8: 7, Reg8: 3, Reg8: 2>  # Address: 00000046
==> 00000043: <Mov>: <Reg8: 7, Reg8: 3>
==> 00000046: <GetById>: <Reg8: 3, Reg8: 0, UInt8: 9, string_id: 37920>  # String: 'dangerouslyAllowInsecureHttpRequests' (Identifier)
==> 0000004c: <LoadConstFalse>: <Reg8: 6>
==> 0000004e: <JStrictEqual>: <Addr8: 7, Reg8: 3, Reg8: 2>  # Address: 00000055
==> 00000052: <Mov>: <Reg8: 6, Reg8: 3>
==> 00000055: <GetById>: <Reg8: 4, Reg8: 0, UInt8: 10, string_id: 39711>  # String: 'customHeaders' (Identifier)
==> 0000005b: <GetById>: <Reg8: 16, Reg8: 0, UInt8: 11, string_id: 38918>  # String: 'additionalHeaders' (Identifier)
==> 00000061: <GetById>: <Reg8: 3, Reg8: 0, UInt8: 12, string_id: 44141>  # String: 'iosCustomBrowser' (Identifier)
==> 00000067: <GetById>: <Reg8: 5, Reg8: 0, UInt8: 13, string_id: 45007>  # String: 'androidAllowCustomBrowsers' (Identifier)
==> 0000006d: <LoadConstNull>: <Reg8: 3>
==> 0000006f: <JStrictEqual>: <Addr8: 7, Reg8: 5, Reg8: 2>  # Address: 00000076
==> 00000073: <Mov>: <Reg8: 3, Reg8: 5>
==> 00000076: <GetById>: <Reg8: 9, Reg8: 0, UInt8: 14, string_id: 36605>  # String: 'connectionTimeoutSeconds' (Identifier)
==> 0000007c: <LoadParam>: <Reg8: 0, UInt8: 2>
==> 0000007f: <GetById>: <Reg8: 11, Reg8: 0, UInt8: 15, string_id: 47335>  # String: 'refreshToken' (Identifier)
==> 00000085: <GetEnvironment>: <Reg8: 0, UInt8: 0>
==> 00000088: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 7>
==> 0000008c: <Call3>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 15, Reg8: 1>
==> 00000092: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 11>
==> 00000096: <Call2>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 13>
==> 0000009b: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 12>
==> 0000009f: <Call2>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 14>
==> 000000a4: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 13>
==> 000000a8: <Call2>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 4>
==> 000000ad: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 14>
==> 000000b1: <Call2>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 16>
==> 000000b6: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 15>
==> 000000ba: <Call2>: <Reg8: 5, Reg8: 5, Reg8: 2, Reg8: 9>
==> 000000bf: <LoadFromEnvironment>: <Reg8: 5, Reg8: 0, UInt8: 1>
==> 000000c3: <GetByIdShort>: <Reg8: 16, Reg8: 5, UInt8: 16, string_id: 122>  # String: 'default' (Identifier)
==> 000000c8: <LoadConstString>: <Reg8: 5, string_id: 19475>  # String: 'Please pass in a refresh token' (String)
==> 000000cc: <Call3>: <Reg8: 5, Reg8: 16, Reg8: 2, Reg8: 11, Reg8: 5>
==> 000000d2: <NewArray>: <Reg8: 5, UInt16: 9>
==> 000000d6: <PutOwnByIndex>: <Reg8: 5, Reg8: 15, UInt8: 0>
==> 000000da: <PutOwnByIndex>: <Reg8: 5, Reg8: 14, UInt8: 1>
==> 000000de: <PutOwnByIndex>: <Reg8: 5, Reg8: 13, UInt8: 2>
==> 000000e2: <PutOwnByIndex>: <Reg8: 5, Reg8: 12, UInt8: 3>
==> 000000e6: <PutOwnByIndex>: <Reg8: 5, Reg8: 11, UInt8: 4>
==> 000000ea: <PutOwnByIndex>: <Reg8: 5, Reg8: 10, UInt8: 5>
==> 000000ee: <PutOwnByIndex>: <Reg8: 5, Reg8: 8, UInt8: 6>
==> 000000f2: <PutOwnByIndex>: <Reg8: 5, Reg8: 1, UInt8: 7>
==> 000000f6: <LoadFromEnvironment>: <Reg8: 8, Reg8: 0, UInt8: 16>
==> 000000fa: <LoadConstString>: <Reg8: 1, string_id: 34784>  # String: 'android' (Identifier)
==> 000000fe: <Call3>: <Reg8: 1, Reg8: 8, Reg8: 2, Reg8: 1, Reg8: 9>
==> 00000104: <PutOwnByIndex>: <Reg8: 5, Reg8: 1, UInt8: 8>
==> 00000108: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 17, string_id: 212>  # String: 'push' (Identifier)
==> 0000010d: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 5, Reg8: 7>
==> 00000112: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 17, string_id: 212>  # String: 'push' (Identifier)
==> 00000117: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 5, Reg8: 6>
==> 0000011c: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 17, string_id: 212>  # String: 'push' (Identifier)
==> 00000121: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 5, Reg8: 4>
==> 00000126: <GetByIdShort>: <Reg8: 1, Reg8: 5, UInt8: 17, string_id: 212>  # String: 'push' (Identifier)
==> 0000012b: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 5, Reg8: 3>
==> 00000130: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 5>
==> 00000134: <LoadFromEnvironment>: <Reg8: 4, Reg8: 0, UInt8: 3>
==> 00000138: <GetById>: <Reg8: 3, Reg8: 4, UInt8: 18, string_id: 42702>  # String: 'refresh' (Identifier)
==> 0000013e: <GetByIdShort>: <Reg8: 0, Reg8: 3, UInt8: 19, string_id: 78>  # String: 'apply' (Identifier)
==> 00000143: <Call3>: <Reg8: 0, Reg8: 0, Reg8: 3, Reg8: 4, Reg8: 5>
==> 00000149: <Call2>: <Reg8: 0, Reg8: 1, Reg8: 2, Reg8: 0>
==> 0000014e: <Ret>: <Reg8: 0>
```

### Function 19100 — retained listing (more.txt)

```text
=> [Function #19100 "?anon_0_" of 992 bytes]: 1 params, frame size=28, strict=0, exc handler=1, debug info=0  @ offset 0x005bb1cf
  [Exception handlers: [start=0x2d, end=0x185, target=0x26d] [start=0x1af, end=0x230, target=0x26d] [start=0x2d, end=0x185, target=0x3ce] [start=0x1af, end=0x235, target=0x3ce] [start=0x26d, end=0x396, target=0x3ce] ]

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
==> 00000004: <JmpTrueLong>: <Addr32: 985, Reg8: 1>  # Address: 000003dd
==> 0000000a: <LoadConstUndefined>: <Reg8: 4>
==> 0000000c: <LoadConstUndefined>: <Reg8: 7>
==> 0000000e: <LoadConstUndefined>: <Reg8: 6>
==> 00000010: <LoadConstUndefined>: <Reg8: 11>
==> 00000012: <LoadConstUndefined>: <Reg8: 16>
==> 00000014: <LoadConstUndefined>: <Reg8: 5>
==> 00000016: <LoadConstUndefined>: <Reg8: 10>
==> 00000018: <GetEnvironment>: <Reg8: 2, UInt8: 2>
==> 0000001b: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 6>
==> 0000001f: <LoadConstTrue>: <Reg8: 1>
==> 00000021: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
==> 00000026: <LoadConstString>: <Reg8: 14, string_id: 33288>  # String: '' (Identifier)
==> 0000002a: <Mov>: <Reg8: 7, Reg8: 14>
==> 0000002d: <GetEnvironment>: <Reg8: 13, UInt8: 3>
==> 00000030: <LoadFromEnvironment>: <Reg8: 3, Reg8: 13, UInt8: 0>
==> 00000034: <LoadFromEnvironment>: <Reg8: 9, Reg8: 13, UInt8: 1>
==> 00000038: <LoadConstUInt8>: <Reg8: 1, UInt8: 20>
==> 0000003b: <GetByVal>: <Reg8: 1, Reg8: 9, Reg8: 1>
==> 0000003f: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
==> 00000044: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 45665>  # String: 'getAppCheckToken' (Identifier)
==> 0000004a: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 4>
==> 0000004e: <SaveGenerator>: <Addr8: 4>  # Address: 00000052
==> 00000050: <Ret>: <Reg8: 1>
==> 00000052: <ResumeGenerator>: <Reg8: 1, Reg8: 3>
==> 00000055: <JmpTrueLong>: <Addr32: 522, Reg8: 3>  # Address: 0000025f
==> 0000005b: <Mov>: <Reg8: 5, Reg8: 1>
==> 0000005e: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 4>
==> 00000062: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 1>
==> 00000067: <SaveGenerator>: <Addr8: 4>  # Address: 0000006b
==> 00000069: <Ret>: <Reg8: 3>
==> 0000006b: <ResumeGenerator>: <Reg8: 3, Reg8: 9>
==> 0000006e: <JmpTrueLong>: <Addr32: 483, Reg8: 9>  # Address: 00000251
==> 00000074: <Mov>: <Reg8: 10, Reg8: 3>
==> 00000077: <LoadFromEnvironment>: <Reg8: 9, Reg8: 13, UInt8: 5>
==> 0000007b: <GetByIdShort>: <Reg8: 17, Reg8: 9, UInt8: 2, string_id: 122>  # String: 'default' (Identifier)
==> 00000080: <LoadConstNull>: <Reg8: 9>
==> 00000082: <Eq>: <Reg8: 18, Reg8: 3, Reg8: 9>
==> 00000086: <LoadConstUndefined>: <Reg8: 15>
==> 00000088: <JmpTrue>: <Addr8: 12, Reg8: 18>  # Address: 00000094
==> 0000008b: <Mov>: <Reg8: 18, Reg8: 10>
==> 0000008e: <GetById>: <Reg8: 15, Reg8: 18, UInt8: 3, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 00000094: <Call2>: <Reg8: 15, Reg8: 17, Reg8: 4, Reg8: 15>
==> 00000099: <Mov>: <Reg8: 16, Reg8: 15>
==> 0000009c: <Eq>: <Reg8: 17, Reg8: 15, Reg8: 9>
==> 000000a0: <LoadConstUndefined>: <Reg8: 15>
==> 000000a2: <JmpTrue>: <Addr8: 9, Reg8: 17>  # Address: 000000ab
==> 000000a5: <GetById>: <Reg8: 15, Reg8: 16, UInt8: 4, string_id: 34525>  # String: 'email' (Identifier)
==> 000000ab: <Mov>: <Reg8: 12, Reg8: 15>
==> 000000ae: <JmpTrue>: <Addr8: 6, Reg8: 15>  # Address: 000000b4
==> 000000b1: <Mov>: <Reg8: 12, Reg8: 14>
==> 000000b4: <Mov>: <Reg8: 7, Reg8: 12>
==> 000000b7: <JmpTrueLong>: <Addr32: 248, Reg8: 5>  # Address: 000001af
==> 000000bd: <LoadFromEnvironment>: <Reg8: 12, Reg8: 13, UInt8: 0>
==> 000000c1: <LoadFromEnvironment>: <Reg8: 14, Reg8: 13, UInt8: 1>
==> 000000c5: <LoadConstUInt8>: <Reg8: 5, UInt8: 21>
==> 000000c8: <GetByVal>: <Reg8: 5, Reg8: 14, Reg8: 5>
==> 000000cc: <Call2>: <Reg8: 5, Reg8: 12, Reg8: 4, Reg8: 5>
==> 000000d1: <GetById>: <Reg8: 12, Reg8: 5, UInt8: 5, string_id: 52005>  # String: 'clearLoginSession' (Identifier)
==> 000000d7: <NewObject>: <Reg8: 5>
==> 000000d9: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 9>
==> 000000dd: <PutNewOwnById>: <Reg8: 5, Reg8: 14, string_id: 45654>  # String: 'tokenRef' (Identifier)
==> 000000e2: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 11>
==> 000000e6: <PutNewOwnById>: <Reg8: 5, Reg8: 14, string_id: 33359>  # String: 'setUserId' (Identifier)
==> 000000eb: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 10>
==> 000000ef: <PutNewOwnById>: <Reg8: 5, Reg8: 14, string_id: 48114>  # String: 'setUpdatedToken' (Identifier)
==> 000000f4: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 12>
==> 000000f8: <PutNewOwnById>: <Reg8: 5, Reg8: 14, string_id: 48184>  # String: 'setTokenDetails' (Identifier)
==> 000000fd: <Call2>: <Reg8: 5, Reg8: 12, Reg8: 4, Reg8: 5>
==> 00000102: <SaveGenerator>: <Addr8: 4>  # Address: 00000106
==> 00000104: <Ret>: <Reg8: 5>
==> 00000106: <ResumeGenerator>: <Reg8: 5, Reg8: 12>
==> 00000109: <JmpTrueLong>: <Addr32: 152, Reg8: 12>  # Address: 000001a1
==> 0000010f: <LoadFromEnvironment>: <Reg8: 14, Reg8: 13, UInt8: 0>
==> 00000113: <LoadFromEnvironment>: <Reg8: 15, Reg8: 13, UInt8: 1>
==> 00000117: <LoadConstUInt8>: <Reg8: 12, UInt8: 22>
==> 0000011a: <GetByVal>: <Reg8: 12, Reg8: 15, Reg8: 12>
==> 0000011e: <Call2>: <Reg8: 12, Reg8: 14, Reg8: 4, Reg8: 12>
==> 00000123: <GetById>: <Reg8: 14, Reg8: 12, UInt8: 6, string_id: 51855>  # String: 'captureLoginDebugInfo' (Identifier)
==> 00000129: <NewObject>: <Reg8: 12>
==> 0000012b: <LoadConstString>: <Reg8: 15, string_id: 7197>  # String: 'APP_CHECK_NO_TOKEN' (String)
==> 0000012f: <PutNewOwnByIdShort>: <Reg8: 12, Reg8: 15, string_id: 166>  # String: 'type' (Identifier)
==> 00000133: <Mov>: <Reg8: 15, Reg8: 10>
==> 00000136: <PutNewOwnById>: <Reg8: 12, Reg8: 15, string_id: 33750>  # String: 'response' (Identifier)
==> 0000013b: <Mov>: <Reg8: 15, Reg8: 7>
==> 0000013e: <PutNewOwnById>: <Reg8: 12, Reg8: 15, string_id: 34525>  # String: 'email' (Identifier)
==> 00000143: <LoadConstString>: <Reg8: 15, string_id: 27806>  # String: 'GetStartedView — App Check token missing after signInMethod' (String)
==> 00000147: <PutNewOwnById>: <Reg8: 12, Reg8: 15, string_id: 35680>  # String: 'extraMessage' (Identifier)
==> 0000014c: <Call2>: <Reg8: 12, Reg8: 14, Reg8: 4, Reg8: 12>
==> 00000151: <SaveGenerator>: <Addr8: 4>  # Address: 00000155
==> 00000153: <Ret>: <Reg8: 12>
==> 00000155: <ResumeGenerator>: <Reg8: 12, Reg8: 14>
==> 00000158: <JmpTrue>: <Addr8: 59, Reg8: 14>  # Address: 00000193
==> 0000015b: <LoadFromEnvironment>: <Reg8: 13, Reg8: 13, UInt8: 7>
==> 0000015f: <GetByIdShort>: <Reg8: 16, Reg8: 13, UInt8: 7, string_id: 0>  # String: 'Alert' (Identifier)
==> 00000164: <GetByIdShort>: <Reg8: 15, Reg8: 16, UInt8: 8, string_id: 71>  # String: 'alert' (Identifier)
==> 00000169: <LoadFromEnvironment>: <Reg8: 17, Reg8: 2, UInt8: 3>
==> 0000016d: <LoadConstString>: <Reg8: 13, string_id: 37222>  # String: 'oopsOnly' (Identifier)
==> 00000171: <Call2>: <Reg8: 14, Reg8: 17, Reg8: 4, Reg8: 13>
==> 00000176: <LoadConstString>: <Reg8: 13, string_id: 42273>  # String: 'somethingWentWrong' (Identifier)
==> 0000017a: <Call2>: <Reg8: 13, Reg8: 17, Reg8: 4, Reg8: 13>
==> 0000017f: <Call3>: <Reg8: 13, Reg8: 15, Reg8: 16, Reg8: 14, Reg8: 13>
==> 00000185: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 6>
==> 00000189: <LoadConstFalse>: <Reg8: 13>
==> 0000018b: <Call2>: <Reg8: 13, Reg8: 14, Reg8: 4, Reg8: 13>
==> 00000190: <CompleteGenerator>: <>
==> 00000191: <Ret>: <Reg8: 4>
==> 00000193: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 6>
==> 00000197: <LoadConstFalse>: <Reg8: 13>
==> 00000199: <Call2>: <Reg8: 13, Reg8: 14, Reg8: 4, Reg8: 13>
==> 0000019e: <CompleteGenerator>: <>
==> 0000019f: <Ret>: <Reg8: 12>
==> 000001a1: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 6>
==> 000001a5: <LoadConstFalse>: <Reg8: 12>
==> 000001a7: <Call2>: <Reg8: 12, Reg8: 13, Reg8: 4, Reg8: 12>
==> 000001ac: <CompleteGenerator>: <>
==> 000001ad: <Ret>: <Reg8: 5>
==> 000001af: <Mov>: <Reg8: 5, Reg8: 10>
==> 000001b2: <Eq>: <Reg8: 12, Reg8: 5, Reg8: 9>
==> 000001b6: <LoadConstUndefined>: <Reg8: 5>
==> 000001b8: <JmpTrue>: <Addr8: 12, Reg8: 12>  # Address: 000001c4
==> 000001bb: <Mov>: <Reg8: 12, Reg8: 10>
==> 000001be: <GetById>: <Reg8: 5, Reg8: 12, UInt8: 3, string_id: 51321>  # String: 'accessToken' (Identifier)
==> 000001c4: <Mov>: <Reg8: 6, Reg8: 5>
==> 000001c7: <Mov>: <Reg8: 5, Reg8: 10>
==> 000001ca: <Eq>: <Reg8: 12, Reg8: 5, Reg8: 9>
==> 000001ce: <LoadConstUndefined>: <Reg8: 5>
==> 000001d0: <JmpTrue>: <Addr8: 9, Reg8: 12>  # Address: 000001d9
==> 000001d3: <GetById>: <Reg8: 5, Reg8: 10, UInt8: 9, string_id: 47335>  # String: 'refreshToken' (Identifier)
==> 000001d9: <Mov>: <Reg8: 11, Reg8: 5>
==> 000001dc: <Mov>: <Reg8: 5, Reg8: 6>
==> 000001df: <JmpFalse>: <Addr8: 81, Reg8: 5>  # Address: 00000230
==> 000001e2: <Mov>: <Reg8: 5, Reg8: 11>
==> 000001e5: <JmpFalse>: <Addr8: 75, Reg8: 5>  # Address: 00000230
==> 000001e8: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 1>
==> 000001ec: <JEqual>: <Addr8: 12, Reg8: 5, Reg8: 9>  # Address: 000001f8
==> 000001f0: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 1>
==> 000001f4: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 4>
==> 000001f8: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 5>
==> 000001fc: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 4>
==> 00000200: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 7>
==> 00000204: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 4>
==> 00000208: <SaveGenerator>: <Addr8: 4>  # Address: 0000020c
==> 0000020a: <Ret>: <Reg8: 5>
==> 0000020c: <ResumeGenerator>: <Reg8: 5, Reg8: 9>
==> 0000020f: <JmpTrue>: <Addr8: 52, Reg8: 9>  # Address: 00000243
==> 00000212: <LoadFromEnvironment>: <Reg8: 10, Reg8: 2, UInt8: 8>
==> 00000216: <Mov>: <Reg8: 9, Reg8: 6>
==> 00000219: <NewObject>: <Reg8: 6>
==> 0000021b: <PutNewOwnById>: <Reg8: 6, Reg8: 11, string_id: 47335>  # String: 'refreshToken' (Identifier)
==> 00000220: <Call3>: <Reg8: 6, Reg8: 10, Reg8: 4, Reg8: 9, Reg8: 6>
==> 00000226: <SaveGenerator>: <Addr8: 4>  # Address: 0000022a
==> 00000228: <Ret>: <Reg8: 6>
==> 0000022a: <ResumeGenerator>: <Reg8: 6, Reg8: 9>
==> 0000022d: <JmpTrue>: <Addr8: 8, Reg8: 9>  # Address: 00000235
==> 00000230: <JmpLong>: <Addr32: 358>  # Address: 00000396
==> 00000235: <LoadFromEnvironment>: <Reg8: 10, Reg8: 2, UInt8: 6>
==> 00000239: <LoadConstFalse>: <Reg8: 9>
==> 0000023b: <Call2>: <Reg8: 9, Reg8: 10, Reg8: 4, Reg8: 9>
==> 00000240: <CompleteGenerator>: <>
==> 00000241: <Ret>: <Reg8: 6>
==> 00000243: <LoadFromEnvironment>: <Reg8: 9, Reg8: 2, UInt8: 6>
==> 00000247: <LoadConstFalse>: <Reg8: 6>
==> 00000249: <Call2>: <Reg8: 6, Reg8: 9, Reg8: 4, Reg8: 6>
==> 0000024e: <CompleteGenerator>: <>
==> 0000024f: <Ret>: <Reg8: 5>
==> 00000251: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 6>
==> 00000255: <LoadConstFalse>: <Reg8: 5>
==> 00000257: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
==> 0000025c: <CompleteGenerator>: <>
==> 0000025d: <Ret>: <Reg8: 3>
==> 0000025f: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 6>
==> 00000263: <LoadConstFalse>: <Reg8: 3>
==> 00000265: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
==> 0000026a: <CompleteGenerator>: <>
==> 0000026b: <Ret>: <Reg8: 1>
==> 0000026d: <Catch>: <Reg8: 8>
==> 0000026f: <GetEnvironment>: <Reg8: 5, UInt8: 3>
==> 00000272: <LoadFromEnvironment>: <Reg8: 3, Reg8: 5, UInt8: 0>
==> 00000276: <LoadFromEnvironment>: <Reg8: 1, Reg8: 5, UInt8: 1>
==> 0000027a: <LoadConstUInt8>: <Reg8: 9, UInt8: 21>
==> 0000027d: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 9>
==> 00000281: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
==> 00000286: <GetById>: <Reg8: 3, Reg8: 1, UInt8: 5, string_id: 52005>  # String: 'clearLoginSession' (Identifier)
==> 0000028c: <NewObject>: <Reg8: 1>
==> 0000028e: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 9>
==> 00000292: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 45654>  # String: 'tokenRef' (Identifier)
==> 00000297: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 11>
==> 0000029b: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 33359>  # String: 'setUserId' (Identifier)
==> 000002a0: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 10>
==> 000002a4: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 48114>  # String: 'setUpdatedToken' (Identifier)
==> 000002a9: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 12>
==> 000002ad: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 48184>  # String: 'setTokenDetails' (Identifier)
==> 000002b2: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
==> 000002b7: <SaveGenerator>: <Addr8: 4>  # Address: 000002bb
==> 000002b9: <Ret>: <Reg8: 1>
==> 000002bb: <ResumeGenerator>: <Reg8: 1, Reg8: 3>
==> 000002be: <JmpTrueLong>: <Addr32: 258, Reg8: 3>  # Address: 000003c0
==> 000002c4: <LoadFromEnvironment>: <Reg8: 6, Reg8: 5, UInt8: 0>
==> 000002c8: <LoadFromEnvironment>: <Reg8: 3, Reg8: 5, UInt8: 1>
==> 000002cc: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 9>
==> 000002d0: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
==> 000002d5: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 10, string_id: 43023>  # String: 'isUserCancelledLogin' (Identifier)
==> 000002db: <Mov>: <Reg8: 3, Reg8: 8>
==> 000002de: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
==> 000002e3: <JmpTrueLong>: <Addr32: 207, Reg8: 3>  # Address: 000003b2
==> 000002e9: <LoadFromEnvironment>: <Reg8: 6, Reg8: 5, UInt8: 0>
==> 000002ed: <LoadFromEnvironment>: <Reg8: 9, Reg8: 5, UInt8: 1>
==> 000002f1: <LoadConstUInt8>: <Reg8: 3, UInt8: 22>
==> 000002f4: <GetByVal>: <Reg8: 3, Reg8: 9, Reg8: 3>
==> 000002f8: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
==> 000002fd: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 6, string_id: 51855>  # String: 'captureLoginDebugInfo' (Identifier)
==> 00000303: <NewObject>: <Reg8: 3>
==> 00000305: <LoadConstString>: <Reg8: 9, string_id: 10246>  # String: 'LOGIN_EXCEPTION' (String)
==> 00000309: <PutNewOwnByIdShort>: <Reg8: 3, Reg8: 9, string_id: 166>  # String: 'type' (Identifier)
==> 0000030d: <Mov>: <Reg8: 10, Reg8: 8>
==> 00000310: <PutNewOwnByIdShort>: <Reg8: 3, Reg8: 10, string_id: 132>  # String: 'error' (Identifier)
==> 00000314: <PutNewOwnById>: <Reg8: 3, Reg8: 7, string_id: 34525>  # String: 'email' (Identifier)
==> 00000319: <LoadConstNull>: <Reg8: 9>
==> 0000031b: <Eq>: <Reg8: 10, Reg8: 10, Reg8: 9>
==> 0000031f: <LoadConstUndefined>: <Reg8: 9>
==> 00000321: <JmpTrue>: <Addr8: 11, Reg8: 10>  # Address: 0000032c
==> 00000324: <Mov>: <Reg8: 10, Reg8: 8>
==> 00000327: <GetByIdShort>: <Reg8: 9, Reg8: 10, UInt8: 11, string_id: 190>  # String: 'message' (Identifier)
==> 0000032c: <Mov>: <Reg8: 7, Reg8: 9>
==> 0000032f: <JmpTrue>: <Addr8: 16, Reg8: 9>  # Address: 0000033f
==> 00000332: <GetGlobalObject>: <Reg8: 9>
==> 00000334: <TryGetById>: <Reg8: 9, Reg8: 9, UInt8: 12, string_id: 40>  # String: 'String' (Identifier)
==> 0000033a: <Call2>: <Reg8: 7, Reg8: 9, Reg8: 4, Reg8: 8>
==> 0000033f: <Mov>: <Reg8: 9, Reg8: 7>
==> 00000342: <GetGlobalObject>: <Reg8: 7>
==> 00000344: <TryGetById>: <Reg8: 7, Reg8: 7, UInt8: 13, string_id: 23>  # String: 'HermesInternal' (Identifier)
==> 0000034a: <GetByIdShort>: <Reg8: 8, Reg8: 7, UInt8: 14, string_id: 107>  # String: 'concat' (Identifier)
==> 0000034f: <LoadConstString>: <Reg8: 7, string_id: 16037>  # String: 'GetStartedView handleLogin threw: ' (String)
==> 00000353: <Call2>: <Reg8: 7, Reg8: 8, Reg8: 7, Reg8: 9>
==> 00000358: <PutNewOwnById>: <Reg8: 3, Reg8: 7, string_id: 35680>  # String: 'extraMessage' (Identifier)
==> 0000035d: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
==> 00000362: <SaveGenerator>: <Addr8: 4>  # Address: 00000366
==> 00000364: <Ret>: <Reg8: 3>
==> 00000366: <ResumeGenerator>: <Reg8: 3, Reg8: 6>
==> 00000369: <JmpTrue>: <Addr8: 59, Reg8: 6>  # Address: 000003a4
==> 0000036c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 5, UInt8: 7>
==> 00000370: <GetByIdShort>: <Reg8: 8, Reg8: 5, UInt8: 7, string_id: 0>  # String: 'Alert' (Identifier)
==> 00000375: <GetByIdShort>: <Reg8: 7, Reg8: 8, UInt8: 8, string_id: 71>  # String: 'alert' (Identifier)
==> 0000037a: <LoadFromEnvironment>: <Reg8: 9, Reg8: 2, UInt8: 3>
==> 0000037e: <LoadConstString>: <Reg8: 5, string_id: 37222>  # String: 'oopsOnly' (Identifier)
==> 00000382: <Call2>: <Reg8: 6, Reg8: 9, Reg8: 4, Reg8: 5>
==> 00000387: <LoadConstString>: <Reg8: 5, string_id: 42273>  # String: 'somethingWentWrong' (Identifier)
==> 0000038b: <Call2>: <Reg8: 5, Reg8: 9, Reg8: 4, Reg8: 5>
==> 00000390: <Call3>: <Reg8: 5, Reg8: 7, Reg8: 8, Reg8: 6, Reg8: 5>
==> 00000396: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 6>
==> 0000039a: <LoadConstFalse>: <Reg8: 5>
==> 0000039c: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
==> 000003a1: <CompleteGenerator>: <>
==> 000003a2: <Ret>: <Reg8: 4>
==> 000003a4: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 6>
==> 000003a8: <LoadConstFalse>: <Reg8: 5>
==> 000003aa: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
==> 000003af: <CompleteGenerator>: <>
==> 000003b0: <Ret>: <Reg8: 3>
==> 000003b2: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 6>
==> 000003b6: <LoadConstFalse>: <Reg8: 3>
==> 000003b8: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
==> 000003bd: <CompleteGenerator>: <>
==> 000003be: <Ret>: <Reg8: 4>
==> 000003c0: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 6>
==> 000003c4: <LoadConstFalse>: <Reg8: 3>
==> 000003c6: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
==> 000003cb: <CompleteGenerator>: <>
==> 000003cc: <Ret>: <Reg8: 1>
==> 000003ce: <Catch>: <Reg8: 1>
==> 000003d0: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 6>
==> 000003d4: <LoadConstFalse>: <Reg8: 2>
==> 000003d6: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 4, Reg8: 2>
==> 000003db: <Throw>: <Reg8: 1>
==> 000003dd: <CompleteGenerator>: <>
==> 000003de: <Ret>: <Reg8: 0>
```

### Function 20174 — retained listing (more.txt)

```text
=> [Function #20174 "?anon_0_" of 787 bytes]: 1 params, frame size=32, strict=0, exc handler=1, debug info=0  @ offset 0x005de83b
  [Exception handlers: [start=0x20, end=0x273, target=0x2f1] [start=0x278, end=0x2c6, target=0x2f1] [start=0x2c9, end=0x2eb, target=0x2f1] ]

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
==> 00000004: <JmpTrueLong>: <Addr32: 780, Reg8: 1>  # Address: 00000310
==> 0000000a: <LoadConstUndefined>: <Reg8: 1>
==> 0000000c: <LoadConstUndefined>: <Reg8: 15>
==> 0000000e: <LoadConstUndefined>: <Reg8: 14>
==> 00000010: <LoadConstUndefined>: <Reg8: 16>
==> 00000012: <LoadConstUndefined>: <Reg8: 11>
==> 00000014: <LoadConstUndefined>: <Reg8: 17>
==> 00000016: <LoadConstUndefined>: <Reg8: 13>
==> 00000018: <LoadConstUndefined>: <Reg8: 12>
==> 0000001a: <LoadConstUndefined>: <Reg8: 9>
==> 0000001c: <LoadConstUndefined>: <Reg8: 7>
==> 0000001e: <LoadConstUndefined>: <Reg8: 5>
==> 00000020: <GetEnvironment>: <Reg8: 4, UInt8: 3>
==> 00000023: <LoadFromEnvironment>: <Reg8: 6, Reg8: 4, UInt8: 0>
==> 00000027: <LoadFromEnvironment>: <Reg8: 3, Reg8: 4, UInt8: 1>
==> 0000002b: <LoadConstUInt8>: <Reg8: 10, UInt8: 12>
==> 0000002e: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 10>
==> 00000032: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 1, Reg8: 3>
==> 00000037: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
==> 0000003d: <GetById>: <Reg8: 3, Reg8: 6, UInt8: 2, string_id: 37182>  # String: 'getItem' (Identifier)
==> 00000043: <LoadConstString>: <Reg8: 8, string_id: 19912>  # String: 'isRecommendedAppUpdateVersion' (String)
==> 00000047: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 6, Reg8: 8>
==> 0000004c: <Mov>: <Reg8: 2, Reg8: 3>
==> 0000004f: <JmpTrue>: <Addr8: 5, Reg8: 3>  # Address: 00000054
==> 00000052: <LoadConstZero>: <Reg8: 2>
==> 00000054: <Mov>: <Reg8: 11, Reg8: 2>
==> 00000057: <LoadFromEnvironment>: <Reg8: 3, Reg8: 4, UInt8: 0>
==> 0000005b: <LoadFromEnvironment>: <Reg8: 6, Reg8: 4, UInt8: 1>
==> 0000005f: <LoadConstUInt8>: <Reg8: 2, UInt8: 13>
==> 00000062: <GetByVal>: <Reg8: 2, Reg8: 6, Reg8: 2>
==> 00000066: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 2>
==> 0000006b: <GetById>: <Reg8: 19, Reg8: 2, UInt8: 3, string_id: 49480>  # String: 'getMethod' (Identifier)
==> 00000071: <LoadFromEnvironment>: <Reg8: 2, Reg8: 4, UInt8: 8>
==> 00000075: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
==> 0000007a: <GetById>: <Reg8: 24, Reg8: 2, UInt8: 5, string_id: 51478>  # String: 'appUpdateVersions' (Identifier)
==> 00000080: <LoadConstString>: <Reg8: 23, string_id: 33288>  # String: '' (Identifier)
==> 00000084: <LoadConstString>: <Reg8: 22, string_id: 20076>  # String: 'Requesting to get app update version' (String)
==> 00000088: <LoadConstString>: <Reg8: 6, string_id: 9493>  # String: 'AppUpdate' (String)
==> 0000008c: <LoadConstUndefined>: <Reg8: 25>
==> 0000008e: <Mov>: <Reg8: 21, Reg8: 6>
==> 00000091: <Call>: <Reg8: 2, Reg8: 19, UInt8: 5>
==> 00000095: <SaveGenerator>: <Addr8: 4>  # Address: 00000099
==> 00000097: <Ret>: <Reg8: 2>
==> 00000099: <ResumeGenerator>: <Reg8: 2, Reg8: 3>
==> 0000009c: <JmpTrueLong>: <Addr32: 594, Reg8: 3>  # Address: 000002ee
==> 000000a2: <Mov>: <Reg8: 17, Reg8: 2>
==> 000000a5: <LoadFromEnvironment>: <Reg8: 3, Reg8: 4, UInt8: 6>
==> 000000a9: <GetByIdShort>: <Reg8: 18, Reg8: 3, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
==> 000000ae: <GetById>: <Reg8: 3, Reg8: 18, UInt8: 6, string_id: 52842>  # String: 'getVersion' (Identifier)
==> 000000b4: <Call1>: <Reg8: 13, Reg8: 3, Reg8: 18>
==> 000000b8: <LoadConstNull>: <Reg8: 18>
==> 000000ba: <Eq>: <Reg8: 19, Reg8: 2, Reg8: 18>
==> 000000be: <LoadConstUndefined>: <Reg8: 3>
==> 000000c0: <JmpTrue>: <Addr8: 29, Reg8: 19>  # Address: 000000dd
==> 000000c3: <Mov>: <Reg8: 19, Reg8: 17>
==> 000000c6: <GetByIdShort>: <Reg8: 19, Reg8: 19, UInt8: 7, string_id: 121>  # String: 'data' (Identifier)
==> 000000cb: <Mov>: <Reg8: 15, Reg8: 19>
==> 000000ce: <Eq>: <Reg8: 19, Reg8: 19, Reg8: 18>
==> 000000d2: <LoadConstUndefined>: <Reg8: 3>
==> 000000d4: <JmpTrue>: <Addr8: 9, Reg8: 19>  # Address: 000000dd
==> 000000d7: <GetById>: <Reg8: 3, Reg8: 15, UInt8: 8, string_id: 39548>  # String: 'forceUpdateVersion' (Identifier)
==> 000000dd: <Mov>: <Reg8: 12, Reg8: 3>
==> 000000e0: <Mov>: <Reg8: 3, Reg8: 17>
==> 000000e3: <Eq>: <Reg8: 15, Reg8: 3, Reg8: 18>
==> 000000e7: <LoadConstUndefined>: <Reg8: 3>
==> 000000e9: <JmpTrue>: <Addr8: 29, Reg8: 15>  # Address: 00000106
==> 000000ec: <Mov>: <Reg8: 15, Reg8: 17>
==> 000000ef: <GetByIdShort>: <Reg8: 15, Reg8: 15, UInt8: 7, string_id: 121>  # String: 'data' (Identifier)
==> 000000f4: <Mov>: <Reg8: 14, Reg8: 15>
==> 000000f7: <Eq>: <Reg8: 15, Reg8: 15, Reg8: 18>
==> 000000fb: <LoadConstUndefined>: <Reg8: 3>
==> 000000fd: <JmpTrue>: <Addr8: 9, Reg8: 15>  # Address: 00000106
==> 00000100: <GetById>: <Reg8: 3, Reg8: 14, UInt8: 9, string_id: 46398>  # String: 'recommendedVersion' (Identifier)
==> 00000106: <Mov>: <Reg8: 9, Reg8: 3>
==> 00000109: <GetEnvironment>: <Reg8: 3, UInt8: 2>
==> 0000010c: <LoadFromEnvironment>: <Reg8: 15, Reg8: 3, UInt8: 3>
==> 00000110: <Mov>: <Reg8: 14, Reg8: 17>
==> 00000113: <Eq>: <Reg8: 19, Reg8: 14, Reg8: 18>
==> 00000117: <LoadConstUndefined>: <Reg8: 14>
==> 00000119: <JmpTrue>: <Addr8: 26, Reg8: 19>  # Address: 00000133
==> 0000011c: <GetByIdShort>: <Reg8: 17, Reg8: 17, UInt8: 7, string_id: 121>  # String: 'data' (Identifier)
==> 00000121: <Mov>: <Reg8: 16, Reg8: 17>
==> 00000124: <Eq>: <Reg8: 17, Reg8: 17, Reg8: 18>
==> 00000128: <LoadConstUndefined>: <Reg8: 14>
==> 0000012a: <JmpTrue>: <Addr8: 9, Reg8: 17>  # Address: 00000133
==> 0000012d: <GetById>: <Reg8: 14, Reg8: 16, UInt8: 10, string_id: 49169>  # String: 'downloadUrl' (Identifier)
==> 00000133: <Call2>: <Reg8: 7, Reg8: 15, Reg8: 1, Reg8: 14>
==> 00000138: <LoadFromEnvironment>: <Reg8: 16, Reg8: 4, UInt8: 0>
==> 0000013c: <LoadFromEnvironment>: <Reg8: 14, Reg8: 4, UInt8: 1>
==> 00000140: <LoadConstUInt8>: <Reg8: 15, UInt8: 14>
==> 00000143: <GetByVal>: <Reg8: 14, Reg8: 14, Reg8: 15>
==> 00000147: <Call2>: <Reg8: 14, Reg8: 16, Reg8: 1, Reg8: 14>
==> 0000014c: <GetById>: <Reg8: 16, Reg8: 14, UInt8: 11, string_id: 52056>  # String: 'compareVersions' (Identifier)
==> 00000152: <Mov>: <Reg8: 14, Reg8: 13>
==> 00000155: <Call3>: <Reg8: 14, Reg8: 16, Reg8: 1, Reg8: 14, Reg8: 12>
==> 0000015b: <LoadConstInt>: <Reg8: 12, Imm32: -1>
==> 00000161: <JStrictEqualLong>: <Addr32: 360, Reg8: 14, Reg8: 12>  # Address: 000002c9
==> 00000168: <Mov>: <Reg8: 14, Reg8: 11>
==> 0000016b: <JmpTrue>: <Addr8: 45, Reg8: 14>  # Address: 00000198
==> 0000016e: <LoadFromEnvironment>: <Reg8: 16, Reg8: 4, UInt8: 0>
==> 00000172: <LoadFromEnvironment>: <Reg8: 14, Reg8: 4, UInt8: 1>
==> 00000176: <GetByVal>: <Reg8: 14, Reg8: 14, Reg8: 15>
==> 0000017a: <Call2>: <Reg8: 14, Reg8: 16, Reg8: 1, Reg8: 14>
==> 0000017f: <GetById>: <Reg8: 16, Reg8: 14, UInt8: 11, string_id: 52056>  # String: 'compareVersions' (Identifier)
==> 00000185: <Mov>: <Reg8: 14, Reg8: 13>
==> 00000188: <Mov>: <Reg8: 13, Reg8: 9>
==> 0000018b: <Call3>: <Reg8: 13, Reg8: 16, Reg8: 1, Reg8: 14, Reg8: 13>
==> 00000191: <JStrictEqualLong>: <Addr32: 231, Reg8: 13, Reg8: 12>  # Address: 00000278
==> 00000198: <Mov>: <Reg8: 13, Reg8: 11>
==> 0000019b: <JmpFalse>: <Addr8: 45, Reg8: 13>  # Address: 000001c8
==> 0000019e: <LoadFromEnvironment>: <Reg8: 14, Reg8: 4, UInt8: 0>
==> 000001a2: <LoadFromEnvironment>: <Reg8: 13, Reg8: 4, UInt8: 1>
==> 000001a6: <GetByVal>: <Reg8: 13, Reg8: 13, Reg8: 15>
==> 000001aa: <Call2>: <Reg8: 13, Reg8: 14, Reg8: 1, Reg8: 13>
==> 000001af: <GetById>: <Reg8: 14, Reg8: 13, UInt8: 11, string_id: 52056>  # String: 'compareVersions' (Identifier)
==> 000001b5: <Mov>: <Reg8: 13, Reg8: 11>
==> 000001b8: <Mov>: <Reg8: 11, Reg8: 9>
==> 000001bb: <Call3>: <Reg8: 11, Reg8: 14, Reg8: 1, Reg8: 13, Reg8: 11>
==> 000001c1: <JStrictEqualLong>: <Addr32: 183, Reg8: 11, Reg8: 12>  # Address: 00000278
==> 000001c8: <LoadFromEnvironment>: <Reg8: 13, Reg8: 4, UInt8: 0>
==> 000001cc: <LoadFromEnvironment>: <Reg8: 12, Reg8: 4, UInt8: 1>
==> 000001d0: <GetByVal>: <Reg8: 11, Reg8: 12, Reg8: 10>
==> 000001d4: <Call2>: <Reg8: 11, Reg8: 13, Reg8: 1, Reg8: 11>
==> 000001d9: <GetById>: <Reg8: 15, Reg8: 11, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
==> 000001df: <GetById>: <Reg8: 14, Reg8: 15, UInt8: 2, string_id: 37182>  # String: 'getItem' (Identifier)
==> 000001e5: <LoadConstString>: <Reg8: 11, string_id: 7367>  # String: 'hasAppIntroVisited' (String)
==> 000001e9: <Call2>: <Reg8: 11, Reg8: 14, Reg8: 15, Reg8: 11>
==> 000001ee: <GetByVal>: <Reg8: 12, Reg8: 12, Reg8: 10>
==> 000001f2: <Call2>: <Reg8: 12, Reg8: 13, Reg8: 1, Reg8: 12>
==> 000001f7: <GetById>: <Reg8: 14, Reg8: 12, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
==> 000001fd: <GetById>: <Reg8: 12, Reg8: 14, UInt8: 2, string_id: 37182>  # String: 'getItem' (Identifier)
==> 00000203: <LoadConstString>: <Reg8: 13, string_id: 19408>  # String: 'hasVisitedPermissionHandler' (String)
==> 00000207: <Call2>: <Reg8: 5, Reg8: 12, Reg8: 14, Reg8: 13>
==> 0000020c: <JmpTrue>: <Addr8: 28, Reg8: 11>  # Address: 00000228
==> 0000020f: <LoadFromEnvironment>: <Reg8: 11, Reg8: 3, UInt8: 0>
==> 00000213: <GetByIdShort>: <Reg8: 14, Reg8: 11, UInt8: 12, string_id: 88>  # String: 'navigation' (Identifier)
==> 00000218: <GetByIdShort>: <Reg8: 12, Reg8: 14, UInt8: 13, string_id: 196>  # String: 'navigate' (Identifier)
==> 0000021d: <LoadConstString>: <Reg8: 11, string_id: 7368>  # String: 'AppIntro' (String)
==> 00000221: <Call2>: <Reg8: 11, Reg8: 12, Reg8: 14, Reg8: 11>
==> 00000226: <Jmp>: <Addr8: 77>  # Address: 00000273
==> 00000228: <JmpTrue>: <Addr8: 67, Reg8: 5>  # Address: 0000026b
==> 0000022b: <LoadFromEnvironment>: <Reg8: 11, Reg8: 4, UInt8: 0>
==> 0000022f: <LoadFromEnvironment>: <Reg8: 5, Reg8: 4, UInt8: 1>
==> 00000233: <GetByVal>: <Reg8: 5, Reg8: 5, Reg8: 10>
==> 00000237: <Call2>: <Reg8: 5, Reg8: 11, Reg8: 1, Reg8: 5>
==> 0000023c: <GetById>: <Reg8: 12, Reg8: 5, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
==> 00000242: <GetById>: <Reg8: 11, Reg8: 12, UInt8: 14, string_id: 46330>  # String: 'setItem' (Identifier)
==> 00000248: <LoadConstString>: <Reg8: 5, string_id: 34601>  # String: 'true' (Identifier)
==> 0000024c: <Call3>: <Reg8: 5, Reg8: 11, Reg8: 12, Reg8: 13, Reg8: 5>
==> 00000252: <LoadFromEnvironment>: <Reg8: 5, Reg8: 3, UInt8: 0>
==> 00000256: <GetByIdShort>: <Reg8: 12, Reg8: 5, UInt8: 12, string_id: 88>  # String: 'navigation' (Identifier)
==> 0000025b: <GetByIdShort>: <Reg8: 11, Reg8: 12, UInt8: 13, string_id: 196>  # String: 'navigate' (Identifier)
==> 00000260: <LoadConstString>: <Reg8: 5, string_id: 19409>  # String: 'PermissionHandler' (String)
==> 00000264: <Call2>: <Reg8: 5, Reg8: 11, Reg8: 12, Reg8: 5>
==> 00000269: <Jmp>: <Addr8: 10>  # Address: 00000273
==> 0000026b: <LoadFromEnvironment>: <Reg8: 5, Reg8: 3, UInt8: 2>
==> 0000026f: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 1>
==> 00000273: <JmpLong>: <Addr32: 154>  # Address: 0000030d
==> 00000278: <LoadFromEnvironment>: <Reg8: 5, Reg8: 4, UInt8: 0>
==> 0000027c: <LoadFromEnvironment>: <Reg8: 4, Reg8: 4, UInt8: 1>
==> 00000280: <GetByVal>: <Reg8: 4, Reg8: 4, Reg8: 10>
==> 00000284: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 1, Reg8: 4>
==> 00000289: <GetById>: <Reg8: 5, Reg8: 4, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
==> 0000028f: <GetById>: <Reg8: 4, Reg8: 5, UInt8: 14, string_id: 46330>  # String: 'setItem' (Identifier)
==> 00000295: <Call3>: <Reg8: 4, Reg8: 4, Reg8: 5, Reg8: 8, Reg8: 9>
==> 0000029b: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 0>
==> 0000029f: <GetByIdShort>: <Reg8: 8, Reg8: 4, UInt8: 12, string_id: 88>  # String: 'navigation' (Identifier)
==> 000002a4: <GetByIdShort>: <Reg8: 5, Reg8: 8, UInt8: 13, string_id: 196>  # String: 'navigate' (Identifier)
==> 000002a9: <NewObjectWithBuffer>: <Reg8: 4, UInt16: 4, UInt16: 2, UInt16: 27545, UInt16: 2110>  # Object: {'isForceUpdateRequired': false, 'isRecommendedUpdate': true}
==> 000002b3: <Mov>: <Reg8: 10, Reg8: 7>
==> 000002b6: <PutNewOwnById>: <Reg8: 4, Reg8: 10, string_id: 37702>  # String: 'forceUpdateUrl' (Identifier)
==> 000002bb: <PutNewOwnById>: <Reg8: 4, Reg8: 9, string_id: 46398>  # String: 'recommendedVersion' (Identifier)
==> 000002c0: <Call3>: <Reg8: 4, Reg8: 5, Reg8: 8, Reg8: 6, Reg8: 4>
==> 000002c6: <CompleteGenerator>: <>
==> 000002c7: <Ret>: <Reg8: 4>
==> 000002c9: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 0>
==> 000002cd: <GetByIdShort>: <Reg8: 5, Reg8: 3, UInt8: 12, string_id: 88>  # String: 'navigation' (Identifier)
==> 000002d2: <GetByIdShort>: <Reg8: 4, Reg8: 5, UInt8: 13, string_id: 196>  # String: 'navigate' (Identifier)
==> 000002d7: <NewObject>: <Reg8: 3>
==> 000002d9: <LoadConstTrue>: <Reg8: 8>
==> 000002db: <PutNewOwnById>: <Reg8: 3, Reg8: 8, string_id: 53396>  # String: 'isForceUpdateRequired' (Identifier)
==> 000002e0: <PutNewOwnById>: <Reg8: 3, Reg8: 7, string_id: 37702>  # String: 'forceUpdateUrl' (Identifier)
==> 000002e5: <Call3>: <Reg8: 3, Reg8: 4, Reg8: 5, Reg8: 6, Reg8: 3>
==> 000002eb: <CompleteGenerator>: <>
==> 000002ec: <Ret>: <Reg8: 3>
==> 000002ee: <CompleteGenerator>: <>
==> 000002ef: <Ret>: <Reg8: 2>
==> 000002f1: <Catch>: <Reg8: 2>
==> 000002f3: <GetEnvironment>: <Reg8: 2, UInt8: 2>
==> 000002f6: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 0>
==> 000002fa: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 12, string_id: 88>  # String: 'navigation' (Identifier)
==> 000002ff: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 13, string_id: 196>  # String: 'navigate' (Identifier)
==> 00000304: <LoadConstString>: <Reg8: 2, string_id: 12996>  # String: 'Dashboard' (String)
==> 00000308: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 4, Reg8: 2>
==> 0000030d: <CompleteGenerator>: <>
==> 0000030e: <Ret>: <Reg8: 1>
==> 00000310: <CompleteGenerator>: <>
==> 00000311: <Ret>: <Reg8: 0>
```

### Function 5078 — retained listing (selected.txt)

```text
=> [Function #5078 "?anon_0_" of 211 bytes]: 1 params, frame size=19, strict=0, exc handler=0, debug info=0  @ offset 0x004036a8

Bytecode listing:

==> 00000000: <StartGenerator>: <>
==> 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
==> 00000004: <JmpTrueLong>: <Addr32: 204, Reg8: 1>  # Address: 000000d0
==> 0000000a: <GetEnvironment>: <Reg8: 9, UInt8: 3>
==> 0000000d: <LoadFromEnvironment>: <Reg8: 3, Reg8: 9, UInt8: 0>
==> 00000011: <LoadFromEnvironment>: <Reg8: 4, Reg8: 9, UInt8: 1>
==> 00000015: <LoadConstUInt8>: <Reg8: 1, UInt8: 31>
==> 00000018: <GetByVal>: <Reg8: 5, Reg8: 4, Reg8: 1>
==> 0000001c: <LoadConstUndefined>: <Reg8: 2>
==> 0000001e: <Call2>: <Reg8: 5, Reg8: 3, Reg8: 2, Reg8: 5>
==> 00000023: <GetById>: <Reg8: 6, Reg8: 5, UInt8: 1, string_id: 34405>  # String: 'firebase' (Identifier)
==> 00000029: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 40066>  # String: 'appCheck' (Identifier)
==> 0000002f: <Call1>: <Reg8: 6, Reg8: 5, Reg8: 6>
==> 00000033: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 3, string_id: 38836>  # String: 'newReactNativeFirebaseAppCheckProvider' (Identifier)
==> 00000039: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 6>
==> 0000003d: <GetById>: <Reg8: 7, Reg8: 5, UInt8: 4, string_id: 34820>  # String: 'configure' (Identifier)
==> 00000043: <NewObject>: <Reg8: 6>
==> 00000045: <NewObject>: <Reg8: 8>
==> 00000047: <LoadConstString>: <Reg8: 10, string_id: 11332>  # String: 'playIntegrity' (String)
==> 0000004b: <PutNewOwnById>: <Reg8: 8, Reg8: 10, string_id: 35831>  # String: 'provider' (Identifier)
==> 00000050: <LoadFromEnvironment>: <Reg8: 9, Reg8: 9, UInt8: 7>
==> 00000054: <GetByIdShort>: <Reg8: 10, Reg8: 9, UInt8: 5, string_id: 122>  # String: 'default' (Identifier)
==> 00000059: <GetById>: <Reg8: 10, Reg8: 10, UInt8: 6, string_id: 43416>  # String: 'ANDROID_APPCHECK_DEBUG_TOKEN' (Identifier)
==> 0000005f: <PutNewOwnById>: <Reg8: 8, Reg8: 10, string_id: 44760>  # String: 'debugToken' (Identifier)
==> 00000064: <PutNewOwnById>: <Reg8: 6, Reg8: 8, string_id: 34784>  # String: 'android' (Identifier)
==> 00000069: <NewObject>: <Reg8: 8>
==> 0000006b: <LoadConstString>: <Reg8: 10, string_id: 10716>  # String: 'appAttestWithDeviceCheckFallback' (String)
==> 0000006f: <PutNewOwnById>: <Reg8: 8, Reg8: 10, string_id: 35831>  # String: 'provider' (Identifier)
==> 00000074: <GetByIdShort>: <Reg8: 9, Reg8: 9, UInt8: 5, string_id: 122>  # String: 'default' (Identifier)
==> 00000079: <GetById>: <Reg8: 9, Reg8: 9, UInt8: 7, string_id: 37303>  # String: 'IOS_APPCHECK_DEBUG_TOKEN' (Identifier)
==> 0000007f: <PutNewOwnById>: <Reg8: 8, Reg8: 9, string_id: 44760>  # String: 'debugToken' (Identifier)
==> 00000084: <PutNewOwnById>: <Reg8: 6, Reg8: 8, string_id: 35749>  # String: 'apple' (Identifier)
==> 00000089: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 5, Reg8: 6>
==> 0000008e: <GetByVal>: <Reg8: 1, Reg8: 4, Reg8: 1>
==> 00000092: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
==> 00000097: <GetById>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 34405>  # String: 'firebase' (Identifier)
==> 0000009d: <GetById>: <Reg8: 1, Reg8: 3, UInt8: 2, string_id: 40066>  # String: 'appCheck' (Identifier)
==> 000000a3: <Call1>: <Reg8: 4, Reg8: 1, Reg8: 3>
==> 000000a7: <GetById>: <Reg8: 3, Reg8: 4, UInt8: 8, string_id: 37764>  # String: 'initializeAppCheck' (Identifier)
==> 000000ad: <NewObject>: <Reg8: 1>
==> 000000af: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 35831>  # String: 'provider' (Identifier)
==> 000000b4: <LoadConstTrue>: <Reg8: 5>
==> 000000b6: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
==> 000000bb: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
==> 000000c0: <SaveGenerator>: <Addr8: 4>  # Address: 000000c4
==> 000000c2: <Ret>: <Reg8: 1>
==> 000000c4: <ResumeGenerator>: <Reg8: 1, Reg8: 3>
==> 000000c7: <JmpTrue>: <Addr8: 6, Reg8: 3>  # Address: 000000cd
==> 000000ca: <CompleteGenerator>: <>
==> 000000cb: <Ret>: <Reg8: 2>
==> 000000cd: <CompleteGenerator>: <>
==> 000000ce: <Ret>: <Reg8: 1>
==> 000000d0: <CompleteGenerator>: <>
==> 000000d1: <Ret>: <Reg8: 0>
```

### Function 29061 — retained listing (blinklast.out)

```text
29061 0x77757c 1386 CreateCode
0000 00000000: <LoadParam>: <Reg8: 18, UInt8: 1>
0003 00000003: <CreateEnvironment>: <Reg8: 0>
0005 00000005: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 18>
0009 00000009: <GetEnvironment>: <Reg8: 9, UInt8: 0>
000c 0000000c: <LoadFromEnvironment>: <Reg8: 5, Reg8: 9, UInt8: 0>
0010 00000010: <LoadFromEnvironment>: <Reg8: 11, Reg8: 9, UInt8: 1>
0014 00000014: <LoadConstUInt8>: <Reg8: 1, UInt8: 9>
0017 00000017: <GetByVal>: <Reg8: 1, Reg8: 11, Reg8: 1>
001b 0000001b: <LoadConstUndefined>: <Reg8: 3>
001d 0000001d: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 3, Reg8: 1>
0022 00000022: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 54358>  # String: 'useTranslation' (Identifier)
0028 00000028: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
002c 0000002c: <GetByIdShort>: <Reg8: 20, Reg8: 1, UInt8: 2, string_id: 2>  # String: 't' (Identifier)
0031 00000031: <LoadFromEnvironment>: <Reg8: 1, Reg8: 9, UInt8: 3>
0035 00000035: <GetByIdShort>: <Reg8: 2, Reg8: 1, UInt8: 3, string_id: 250>  # String: 'useState' (Identifier)
003a 0000003a: <LoadConstFalse>: <Reg8: 30>
003c 0000003c: <Call2>: <Reg8: 6, Reg8: 2, Reg8: 3, Reg8: 30>
0041 00000041: <LoadFromEnvironment>: <Reg8: 2, Reg8: 9, UInt8: 2>
0045 00000045: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
004a 0000004a: <LoadConstUInt8>: <Reg8: 8, UInt8: 2>
004d 0000004d: <Call3>: <Reg8: 7, Reg8: 4, Reg8: 3, Reg8: 6, Reg8: 8>
0053 00000053: <LoadConstZero>: <Reg8: 6>
0055 00000055: <GetByVal>: <Reg8: 10, Reg8: 7, Reg8: 6>
0059 00000059: <LoadConstUInt8>: <Reg8: 4, UInt8: 1>
005c 0000005c: <GetByVal>: <Reg8: 7, Reg8: 7, Reg8: 4>
0060 00000060: <StoreToEnvironment>: <Reg8: 0, UInt8: 1, Reg8: 7>
0064 00000064: <GetByIdShort>: <Reg8: 12, Reg8: 1, UInt8: 3, string_id: 250>  # String: 'useState' (Identifier)
0069 00000069: <NewObject>: <Reg8: 7>
006b 0000006b: <Call2>: <Reg8: 12, Reg8: 12, Reg8: 3, Reg8: 7>
0070 00000070: <GetByIdShort>: <Reg8: 7, Reg8: 2, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0075 00000075: <Call3>: <Reg8: 7, Reg8: 7, Reg8: 3, Reg8: 12, Reg8: 8>
007b 0000007b: <GetByVal>: <Reg8: 27, Reg8: 7, Reg8: 6>
007f 0000007f: <GetByVal>: <Reg8: 7, Reg8: 7, Reg8: 4>
0083 00000083: <StoreToEnvironment>: <Reg8: 0, UInt8: 2, Reg8: 7>
0087 00000087: <GetByIdShort>: <Reg8: 7, Reg8: 1, UInt8: 3, string_id: 250>  # String: 'useState' (Identifier)
008c 0000008c: <Call2>: <Reg8: 7, Reg8: 7, Reg8: 3, Reg8: 30>
0091 00000091: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0096 00000096: <Call3>: <Reg8: 2, Reg8: 2, Reg8: 3, Reg8: 7, Reg8: 8>
009c 0000009c: <GetByVal>: <Reg8: 8, Reg8: 2, Reg8: 6>
00a0 000000a0: <GetByVal>: <Reg8: 2, Reg8: 2, Reg8: 4>
00a4 000000a4: <GetByIdShort>: <Reg8: 2, Reg8: 18, UInt8: 5, string_id: 218>  # String: 'route' (Identifier)
00a9 000000a9: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 6, string_id: 205>  # String: 'params' (Identifier)
00ae 000000ae: <GetById>: <Reg8: 14, Reg8: 2, UInt8: 7, string_id: 52585>  # String: 'fromSettings' (Identifier)
00b4 000000b4: <GetByIdShort>: <Reg8: 2, Reg8: 1, UInt8: 8, string_id: 247>  # String: 'useEffect' (Identifier)
00b9 000000b9: <CreateClosure>: <Reg8: 1, Reg8: 0, function_id: 29062>  # Function: [#29062  of 54 bytes]: 1 params @ offset 0x00777ae6
00be 000000be: <NewArray>: <Reg8: 0, UInt16: 0>
00c2 000000c2: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
00c8 000000c8: <LoadFromEnvironment>: <Reg8: 7, Reg8: 9, UInt8: 9>
00cc 000000cc: <GetByIdShort>: <Reg8: 2, Reg8: 7, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
00d1 000000d1: <GetByIdShort>: <Reg8: 1, Reg8: 7, UInt8: 10, string_id: 22>  # String: 'Fragment' (Identifier)
00d6 000000d6: <NewObject>: <Reg8: 0>
00d8 000000d8: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 11, string_id: 169>  # String: 'jsxs' (Identifier)
00dd 000000dd: <LoadConstUInt8>: <Reg8: 4, UInt8: 11>
00e0 000000e0: <GetByVal>: <Reg8: 4, Reg8: 11, Reg8: 4>
00e4 000000e4: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
00e9 000000e9: <GetById>: <Reg8: 5, Reg8: 4, UInt8: 12, string_id: 42945>  # String: 'SafeAreaView' (Identifier)
00ef 000000ef: <NewObject>: <Reg8: 4>
00f1 000000f1: <LoadFromEnvironment>: <Reg8: 13, Reg8: 9, UInt8: 5>
00f5 000000f5: <GetByIdShort>: <Reg8: 11, Reg8: 13, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
00fa 000000fa: <GetByIdShort>: <Reg8: 11, Reg8: 11, UInt8: 13, string_id: 220>  # String: 'safeArea' (Identifier)
00ff 000000ff: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 11, string_id: 116>  # String: 'style' (Identifier)
0103 00000103: <GetByIdShort>: <Reg8: 12, Reg8: 7, UInt8: 11, string_id: 169>  # String: 'jsxs' (Identifier)
0108 00000108: <LoadFromEnvironment>: <Reg8: 7, Reg8: 9, UInt8: 4>
010c 0000010c: <GetByIdShort>: <Reg8: 11, Reg8: 7, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
0111 00000111: <NewObjectWithBufferLong>: <Reg8: 7, UInt16: 4, UInt16: 2, UInt32: 30671, UInt32: 84053>  # Object: {'accessible': false, 'accessibilityLabel': 'CreateCode Title view'}
011f 0000011f: <GetByIdShort>: <Reg8: 13, Reg8: 13, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0124 00000124: <GetById>: <Reg8: 13, Reg8: 13, UInt8: 15, string_id: 40827>  # String: 'surfaceView' (Identifier)
012a 0000012a: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 13, string_id: 116>  # String: 'style' (Identifier)
012e 0000012e: <Mov>: <Reg8: 15, Reg8: 14>
0131 00000131: <JmpFalse>: <Addr8: 85, Reg8: 15>  # Address: 00000186
0134 00000134: <LoadFromEnvironment>: <Reg8: 13, Reg8: 9, UInt8: 9>
0138 00000138: <GetByIdShort>: <Reg8: 17, Reg8: 13, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
013d 0000013d: <LoadFromEnvironment>: <Reg8: 13, Reg8: 9, UInt8: 6>
0141 00000141: <GetByIdShort>: <Reg8: 16, Reg8: 13, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0146 00000146: <NewObject>: <Reg8: 13>
0148 00000148: <LoadFromEnvironment>: <Reg8: 19, Reg8: 9, UInt8: 8>
014c 0000014c: <GetByIdShort>: <Reg8: 19, Reg8: 19, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0151 00000151: <GetById>: <Reg8: 19, Reg8: 19, UInt8: 16, string_id: 44257>  # String: 'ICON_BACK' (Identifier)
0157 00000157: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 19, string_id: 152>  # String: 'icon' (Identifier)
015b 0000015b: <LoadConstString>: <Reg8: 19, string_id: 13168>  # String: 'CreateCode Header' (String)
015f 0000015f: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 19, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
0163 00000163: <GetByIdShort>: <Reg8: 19, Reg8: 18, UInt8: 17, string_id: 88>  # String: 'navigation' (Identifier)
0168 00000168: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 19, string_id: 88>  # String: 'navigation' (Identifier)
016c 0000016c: <LoadConstString>: <Reg8: 19, string_id: 44509>  # String: 'blinkCode' (Identifier)
0170 00000170: <Call2>: <Reg8: 19, Reg8: 20, Reg8: 3, Reg8: 19>
0175 00000175: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 19, string_id: 239>  # String: 'title' (Identifier)
0179 00000179: <LoadConstTrue>: <Reg8: 19>
017b 0000017b: <PutNewOwnById>: <Reg8: 13, Reg8: 19, string_id: 41553>  # String: 'newDesign' (Identifier)
0180 00000180: <Call3>: <Reg8: 15, Reg8: 17, Reg8: 3, Reg8: 16, Reg8: 13>
0186 00000186: <NewArray>: <Reg8: 13, UInt16: 2>
018a 0000018a: <PutOwnByIndex>: <Reg8: 13, Reg8: 15, UInt8: 0>
018e 0000018e: <Not>: <Reg8: 14, Reg8: 14>
0191 00000191: <JmpFalse>: <Addr8: 78, Reg8: 14>  # Address: 000001df
0194 00000194: <LoadFromEnvironment>: <Reg8: 15, Reg8: 9, UInt8: 9>
0198 00000198: <GetByIdShort>: <Reg8: 17, Reg8: 15, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
019d 0000019d: <LoadFromEnvironment>: <Reg8: 15, Reg8: 9, UInt8: 6>
01a1 000001a1: <GetByIdShort>: <Reg8: 16, Reg8: 15, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
01a6 000001a6: <NewObject>: <Reg8: 15>
01a8 000001a8: <LoadFromEnvironment>: <Reg8: 19, Reg8: 9, UInt8: 8>
01ac 000001ac: <GetByIdShort>: <Reg8: 19, Reg8: 19, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
01b1 000001b1: <GetById>: <Reg8: 19, Reg8: 19, UInt8: 18, string_id: 42125>  # String: 'ICON_CLOSE' (Identifier)
01b7 000001b7: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 19, string_id: 152>  # String: 'icon' (Identifier)
01bb 000001bb: <LoadConstString>: <Reg8: 19, string_id: 13169>  # String: 'CreateCode Header icon' (String)
01bf 000001bf: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 19, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
01c3 000001c3: <GetByIdShort>: <Reg8: 18, Reg8: 18, UInt8: 17, string_id: 88>  # String: 'navigation' (Identifier)
01c8 000001c8: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 18, string_id: 88>  # String: 'navigation' (Identifier)
01cc 000001cc: <LoadConstString>: <Reg8: 18, string_id: 44509>  # String: 'blinkCode' (Identifier)
01d0 000001d0: <Call2>: <Reg8: 18, Reg8: 20, Reg8: 3, Reg8: 18>
01d5 000001d5: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 18, string_id: 239>  # String: 'title' (Identifier)
01d9 000001d9: <Call3>: <Reg8: 14, Reg8: 17, Reg8: 3, Reg8: 16, Reg8: 15>
01df 000001df: <PutOwnByIndex>: <Reg8: 13, Reg8: 14, UInt8: 1>
01e3 000001e3: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 13, string_id: 98>  # String: 'children' (Identifier)
01e7 000001e7: <Call3>: <Reg8: 11, Reg8: 12, Reg8: 3, Reg8: 11, Reg8: 7>
01ed 000001ed: <NewArray>: <Reg8: 7, UInt16: 2>
01f1 000001f1: <PutOwnByIndex>: <Reg8: 7, Reg8: 11, UInt8: 0>
01f5 000001f5: <LoadFromEnvironment>: <Reg8: 17, Reg8: 9, UInt8: 9>
01f9 000001f9: <GetByIdShort>: <Reg8: 11, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
01fe 000001fe: <JmpTrueLong>: <Addr32: 833, Reg8: 10>  # Address: 0000053f
0204 00000204: <GetByIdShort>: <Reg8: 12, Reg8: 17, UInt8: 10, string_id: 22>  # String: 'Fragment' (Identifier)
0209 00000209: <NewObject>: <Reg8: 10>
020b 0000020b: <JmpTrueLong>: <Addr32: 693, Reg8: 8>  # Address: 000004c0
0211 00000211: <GetByIdShort>: <Reg8: 14, Reg8: 17, UInt8: 11, string_id: 169>  # String: 'jsxs' (Identifier)
0216 00000216: <LoadFromEnvironment>: <Reg8: 21, Reg8: 9, UInt8: 4>
021a 0000021a: <GetByIdShort>: <Reg8: 13, Reg8: 21, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
021f 0000021f: <NewObjectWithBufferLong>: <Reg8: 8, UInt16: 5, UInt16: 4, UInt32: 41742, UInt32: 72163>  # Object: {'style': null, 'testID': 'final View', 'accessibilityLabel': 'final View', 'accessible': false}
022d 0000022d: <LoadFromEnvironment>: <Reg8: 22, Reg8: 9, UInt8: 5>
0231 00000231: <GetByIdShort>: <Reg8: 15, Reg8: 22, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0236 00000236: <GetById>: <Reg8: 15, Reg8: 15, UInt8: 19, string_id: 51885>  # String: 'cardView' (Identifier)
023c 0000023c: <PutById>: <Reg8: 8, Reg8: 15, UInt8: 1, string_id: 116>  # String: 'style' (Identifier)
0242 00000242: <GetByIdShort>: <Reg8: 18, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0247 00000247: <GetByIdShort>: <Reg8: 16, Reg8: 21, UInt8: 20, string_id: 44>  # String: 'Text' (Identifier)
024c 0000024c: <NewObjectWithBufferLong>: <Reg8: 15, UInt16: 4, UInt16: 2, UInt32: 26822, UInt32: 84057>  # Object: {'testID': 'blink Code Generated Desc', 'accessibilityLabel': 'blinkCodeGeneratedDesc'}
025a 0000025a: <LoadConstString>: <Reg8: 19, string_id: 49486>  # String: 'blinkCodeGeneratedDesc' (Identifier)
025e 0000025e: <GetByIdShort>: <Reg8: 23, Reg8: 22, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0263 00000263: <GetById>: <Reg8: 23, Reg8: 23, UInt8: 21, string_id: 39511>  # String: 'codeDescription' (Identifier)
0269 00000269: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 23, string_id: 116>  # String: 'style' (Identifier)
026d 0000026d: <Call2>: <Reg8: 19, Reg8: 20, Reg8: 3, Reg8: 19>
0272 00000272: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 19, string_id: 98>  # String: 'children' (Identifier)
0276 00000276: <Call3>: <Reg8: 16, Reg8: 18, Reg8: 3, Reg8: 16, Reg8: 15>
027c 0000027c: <NewArray>: <Reg8: 15, UInt16: 4>
0280 00000280: <PutOwnByIndex>: <Reg8: 15, Reg8: 16, UInt8: 0>
0284 00000284: <GetByIdShort>: <Reg8: 19, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0289 00000289: <GetByIdShort>: <Reg8: 18, Reg8: 21, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
028e 0000028e: <NewObject>: <Reg8: 16>
0290 00000290: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 30, string_id: 69>  # String: 'accessible' (Identifier)
0294 00000294: <GetByIdShort>: <Reg8: 22, Reg8: 22, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0299 00000299: <GetById>: <Reg8: 22, Reg8: 22, UInt8: 22, string_id: 36613>  # String: 'codeData' (Identifier)
029f 0000029f: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 22, string_id: 116>  # String: 'style' (Identifier)
02a3 000002a3: <GetByIdShort>: <Reg8: 23, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
02a8 000002a8: <GetByIdShort>: <Reg8: 22, Reg8: 21, UInt8: 20, string_id: 44>  # String: 'Text' (Identifier)
02ad 000002ad: <NewObject>: <Reg8: 21>
02af 000002af: <GetGlobalObject>: <Reg8: 26>
02b1 000002b1: <TryGetById>: <Reg8: 28, Reg8: 26, UInt8: 23, string_id: 40>  # String: 'String' (Identifier)
02b7 000002b7: <LoadConstNull>: <Reg8: 25>
02b9 000002b9: <Neq>: <Reg8: 29, Reg8: 27, Reg8: 25>
02bd 000002bd: <LoadConstString>: <Reg8: 31, string_id: 25969>  # String: 'textValue' (String)
02c1 000002c1: <Mov>: <Reg8: 24, Reg8: 31>
02c4 000002c4: <JmpFalse>: <Addr8: 19, Reg8: 29>  # Address: 000002d7
02c7 000002c7: <GetByIdShort>: <Reg8: 29, Reg8: 27, UInt8: 24, string_id: 100>  # String: 'code' (Identifier)
02cc 000002cc: <Mov>: <Reg8: 24, Reg8: 31>
02cf 000002cf: <JmpFalse>: <Addr8: 8, Reg8: 29>  # Address: 000002d7
02d2 000002d2: <GetByIdShort>: <Reg8: 24, Reg8: 27, UInt8: 24, string_id: 100>  # String: 'code' (Identifier)
02d7 000002d7: <Call2>: <Reg8: 24, Reg8: 28, Reg8: 3, Reg8: 24>
02dc 000002dc: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 24, string_id: 234>  # String: 'testID' (Identifier)
02e0 000002e0: <LoadConstString>: <Reg8: 24, string_id: 47037>  # String: 'underCodeData' (Identifier)
02e4 000002e4: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 24, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
02e8 000002e8: <LoadFromEnvironment>: <Reg8: 24, Reg8: 9, UInt8: 5>
02ec 000002ec: <GetByIdShort>: <Reg8: 24, Reg8: 24, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
02f1 000002f1: <GetById>: <Reg8: 24, Reg8: 24, UInt8: 25, string_id: 47037>  # String: 'underCodeData' (Identifier)
02f7 000002f7: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 24, string_id: 116>  # String: 'style' (Identifier)
02fb 000002fb: <Eq>: <Reg8: 28, Reg8: 27, Reg8: 25>
02ff 000002ff: <LoadConstUndefined>: <Reg8: 24>
0301 00000301: <JmpTrue>: <Addr8: 8, Reg8: 28>  # Address: 00000309
0304 00000304: <GetByIdShort>: <Reg8: 24, Reg8: 27, UInt8: 24, string_id: 100>  # String: 'code' (Identifier)
0309 00000309: <JmpFalse>: <Addr8: 8, Reg8: 24>  # Address: 00000311
030c 0000030c: <GetByIdShort>: <Reg8: 24, Reg8: 27, UInt8: 24, string_id: 100>  # String: 'code' (Identifier)
0311 00000311: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 24, string_id: 98>  # String: 'children' (Identifier)
0315 00000315: <Call3>: <Reg8: 21, Reg8: 23, Reg8: 3, Reg8: 22, Reg8: 21>
031b 0000031b: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 21, string_id: 98>  # String: 'children' (Identifier)
031f 0000031f: <Call3>: <Reg8: 16, Reg8: 19, Reg8: 3, Reg8: 18, Reg8: 16>
0325 00000325: <PutOwnByIndex>: <Reg8: 15, Reg8: 16, UInt8: 1>
0329 00000329: <LoadFromEnvironment>: <Reg8: 23, Reg8: 9, UInt8: 9>
032d 0000032d: <GetByIdShort>: <Reg8: 19, Reg8: 23, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0332 00000332: <LoadFromEnvironment>: <Reg8: 22, Reg8: 9, UInt8: 4>
0336 00000336: <GetByIdShort>: <Reg8: 18, Reg8: 22, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
033b 0000033b: <NewObject>: <Reg8: 16>
033d 0000033d: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 30, string_id: 69>  # String: 'accessible' (Identifier)
0341 00000341: <LoadFromEnvironment>: <Reg8: 29, Reg8: 9, UInt8: 5>
0345 00000345: <GetByIdShort>: <Reg8: 21, Reg8: 29, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
034a 0000034a: <GetById>: <Reg8: 21, Reg8: 21, UInt8: 26, string_id: 49674>  # String: 'expireView' (Identifier)
0350 00000350: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 21, string_id: 116>  # String: 'style' (Identifier)
0354 00000354: <GetByIdShort>: <Reg8: 28, Reg8: 23, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0359 00000359: <GetByIdShort>: <Reg8: 24, Reg8: 22, UInt8: 20, string_id: 44>  # String: 'Text' (Identifier)
035e 0000035e: <NewObjectWithBufferLong>: <Reg8: 21, UInt16: 4, UInt16: 2, UInt32: 26822, UInt32: 84062>  # Object: {'testID': 'Blink Code will expire at:', 'accessibilityLabel': 'blinkCodeWillExpireAt'}
036c 0000036c: <LoadConstString>: <Reg8: 31, string_id: 38043>  # String: 'blinkCodeWillExpireAt' (Identifier)
0370 00000370: <GetByIdShort>: <Reg8: 32, Reg8: 29, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0375 00000375: <GetById>: <Reg8: 32, Reg8: 32, UInt8: 27, string_id: 43448>  # String: 'eTextView' (Identifier)
037b 0000037b: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 32, string_id: 116>  # String: 'style' (Identifier)
037f 0000037f: <Call2>: <Reg8: 31, Reg8: 20, Reg8: 3, Reg8: 31>
0384 00000384: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 31, string_id: 98>  # String: 'children' (Identifier)
0388 00000388: <Call3>: <Reg8: 21, Reg8: 28, Reg8: 3, Reg8: 24, Reg8: 21>
038e 0000038e: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 21, string_id: 98>  # String: 'children' (Identifier)
0392 00000392: <Call3>: <Reg8: 16, Reg8: 19, Reg8: 3, Reg8: 18, Reg8: 16>
0398 00000398: <PutOwnByIndex>: <Reg8: 15, Reg8: 16, UInt8: 2>
039c 0000039c: <GetByIdShort>: <Reg8: 19, Reg8: 23, UInt8: 11, string_id: 169>  # String: 'jsxs' (Identifier)
03a1 000003a1: <GetByIdShort>: <Reg8: 18, Reg8: 22, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
03a6 000003a6: <NewObject>: <Reg8: 16>
03a8 000003a8: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 30, string_id: 69>  # String: 'accessible' (Identifier)
03ac 000003ac: <GetByIdShort>: <Reg8: 21, Reg8: 29, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
03b1 000003b1: <GetById>: <Reg8: 21, Reg8: 21, UInt8: 28, string_id: 49672>  # String: 'expireTime' (Identifier)
03b7 000003b7: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 21, string_id: 116>  # String: 'style' (Identifier)
03bb 000003bb: <GetByIdShort>: <Reg8: 28, Reg8: 23, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
03c0 000003c0: <GetById>: <Reg8: 24, Reg8: 22, UInt8: 29, string_id: 37081>  # String: 'Image' (Identifier)
03c6 000003c6: <NewObject>: <Reg8: 21>
03c8 000003c8: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 30, string_id: 69>  # String: 'accessible' (Identifier)
03cc 000003cc: <LoadFromEnvironment>: <Reg8: 30, Reg8: 9, UInt8: 8>
03d0 000003d0: <GetByIdShort>: <Reg8: 30, Reg8: 30, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
03d5 000003d5: <GetById>: <Reg8: 30, Reg8: 30, UInt8: 30, string_id: 40327>  # String: 'TIME_ICON' (Identifier)
03db 000003db: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 30, string_id: 54>  # String: 'source' (Identifier)
03df 000003df: <GetByIdShort>: <Reg8: 29, Reg8: 29, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
03e4 000003e4: <GetById>: <Reg8: 29, Reg8: 29, UInt8: 31, string_id: 45135>  # String: 'timeIcon' (Identifier)
03ea 000003ea: <PutNewOwnByIdShort>: <Reg8: 21, Reg8: 29, string_id: 116>  # String: 'style' (Identifier)
03ee 000003ee: <Call3>: <Reg8: 24, Reg8: 28, Reg8: 3, Reg8: 24, Reg8: 21>
03f4 000003f4: <NewArray>: <Reg8: 21, UInt16: 2>
03f8 000003f8: <PutOwnByIndex>: <Reg8: 21, Reg8: 24, UInt8: 0>
03fc 000003fc: <GetByIdShort>: <Reg8: 24, Reg8: 23, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0401 00000401: <GetByIdShort>: <Reg8: 23, Reg8: 22, UInt8: 20, string_id: 44>  # String: 'Text' (Identifier)
0406 00000406: <NewObject>: <Reg8: 22>
0408 00000408: <TryGetById>: <Reg8: 28, Reg8: 26, UInt8: 23, string_id: 40>  # String: 'String' (Identifier)
040e 0000040e: <LoadFromEnvironment>: <Reg8: 30, Reg8: 9, UInt8: 0>
0412 00000412: <LoadFromEnvironment>: <Reg8: 26, Reg8: 9, UInt8: 1>
0416 00000416: <LoadConstUInt8>: <Reg8: 29, UInt8: 10>
0419 00000419: <GetByVal>: <Reg8: 26, Reg8: 26, Reg8: 29>
041d 0000041d: <Call2>: <Reg8: 26, Reg8: 30, Reg8: 3, Reg8: 26>
0422 00000422: <GetById>: <Reg8: 30, Reg8: 26, UInt8: 32, string_id: 42994>  # String: 'onlyTimeFromDateLocal' (Identifier)
0428 00000428: <Eq>: <Reg8: 31, Reg8: 27, Reg8: 25>
042c 0000042c: <LoadConstUndefined>: <Reg8: 26>
042e 0000042e: <JmpTrue>: <Addr8: 9, Reg8: 31>  # Address: 00000437
0431 00000431: <GetById>: <Reg8: 26, Reg8: 27, UInt8: 33, string_id: 51849>  # String: 'expiresInMinutes' (Identifier)
0437 00000437: <Call2>: <Reg8: 26, Reg8: 30, Reg8: 3, Reg8: 26>
043c 0000043c: <Call2>: <Reg8: 26, Reg8: 28, Reg8: 3, Reg8: 26>
0441 00000441: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 26, string_id: 234>  # String: 'testID' (Identifier)
0445 00000445: <LoadConstString>: <Reg8: 26, string_id: 9127>  # String: 'expires In Minutes' (String)
0449 00000449: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 26, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
044d 0000044d: <LoadFromEnvironment>: <Reg8: 26, Reg8: 9, UInt8: 5>
0451 00000451: <GetByIdShort>: <Reg8: 26, Reg8: 26, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0456 00000456: <GetById>: <Reg8: 26, Reg8: 26, UInt8: 27, string_id: 43448>  # String: 'eTextView' (Identifier)
045c 0000045c: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 26, string_id: 116>  # String: 'style' (Identifier)
0460 00000460: <LoadFromEnvironment>: <Reg8: 28, Reg8: 9, UInt8: 0>
0464 00000464: <LoadFromEnvironment>: <Reg8: 26, Reg8: 9, UInt8: 1>
0468 00000468: <GetByVal>: <Reg8: 26, Reg8: 26, Reg8: 29>
046c 0000046c: <Call2>: <Reg8: 26, Reg8: 28, Reg8: 3, Reg8: 26>
0471 00000471: <GetById>: <Reg8: 26, Reg8: 26, UInt8: 32, string_id: 42994>  # String: 'onlyTimeFromDateLocal' (Identifier)
0477 00000477: <Eq>: <Reg8: 28, Reg8: 27, Reg8: 25>
047b 0000047b: <LoadConstUndefined>: <Reg8: 25>
047d 0000047d: <JmpTrue>: <Addr8: 9, Reg8: 28>  # Address: 00000486
0480 00000480: <GetById>: <Reg8: 25, Reg8: 27, UInt8: 33, string_id: 51849>  # String: 'expiresInMinutes' (Identifier)
0486 00000486: <Call2>: <Reg8: 25, Reg8: 26, Reg8: 3, Reg8: 25>
048b 0000048b: <PutNewOwnByIdShort>: <Reg8: 22, Reg8: 25, string_id: 98>  # String: 'children' (Identifier)
048f 0000048f: <Call3>: <Reg8: 22, Reg8: 24, Reg8: 3, Reg8: 23, Reg8: 22>
0495 00000495: <PutOwnByIndex>: <Reg8: 21, Reg8: 22, UInt8: 1>
0499 00000499: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 21, string_id: 98>  # String: 'children' (Identifier)
049d 0000049d: <Call3>: <Reg8: 16, Reg8: 19, Reg8: 3, Reg8: 18, Reg8: 16>
04a3 000004a3: <PutOwnByIndex>: <Reg8: 15, Reg8: 16, UInt8: 3>
04a7 000004a7: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 15, string_id: 98>  # String: 'children' (Identifier)
04ab 000004ab: <Call3>: <Reg8: 8, Reg8: 14, Reg8: 3, Reg8: 13, Reg8: 8>
04b1 000004b1: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 8, string_id: 98>  # String: 'children' (Identifier)
04b5 000004b5: <Call3>: <Reg8: 8, Reg8: 11, Reg8: 3, Reg8: 12, Reg8: 10>
04bb 000004bb: <JmpLong>: <Addr32: 130>  # Address: 0000053d
04c0 000004c0: <GetByIdShort>: <Reg8: 15, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
04c5 000004c5: <LoadFromEnvironment>: <Reg8: 16, Reg8: 9, UInt8: 4>
04c9 000004c9: <GetByIdShort>: <Reg8: 14, Reg8: 16, UInt8: 14, string_id: 30>  # String: 'View' (Identifier)
04ce 000004ce: <NewObjectWithBufferLong>: <Reg8: 13, UInt16: 4, UInt16: 2, UInt32: 30671, UInt32: 84067>  # Object: {'accessible': false, 'accessibilityLabel': 'CreateCode Empty message list'}
04dc 000004dc: <LoadFromEnvironment>: <Reg8: 19, Reg8: 9, UInt8: 5>
04e0 000004e0: <GetByIdShort>: <Reg8: 18, Reg8: 19, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
04e5 000004e5: <GetById>: <Reg8: 18, Reg8: 18, UInt8: 34, string_id: 45546>  # String: 'emptyMsgList' (Identifier)
04eb 000004eb: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 18, string_id: 116>  # String: 'style' (Identifier)
04ef 000004ef: <GetByIdShort>: <Reg8: 18, Reg8: 17, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
04f4 000004f4: <GetByIdShort>: <Reg8: 17, Reg8: 16, UInt8: 20, string_id: 44>  # String: 'Text' (Identifier)
04f9 000004f9: <NewObjectWithBufferLong>: <Reg8: 16, UInt16: 4, UInt16: 2, UInt32: 26822, UInt32: 84071>  # Object: {'testID': 'CreateCode noMsg', 'accessibilityLabel': 'CreateCode noMsg'}
0507 00000507: <GetByIdShort>: <Reg8: 19, Reg8: 19, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
050c 0000050c: <GetById>: <Reg8: 19, Reg8: 19, UInt8: 35, string_id: 41920>  # String: 'titleDescBlank' (Identifier)
0512 00000512: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 19, string_id: 116>  # String: 'style' (Identifier)
0516 00000516: <LoadConstString>: <Reg8: 19, string_id: 13031>  # String: 'errorCreatingBlinkCode' (String)
051a 0000051a: <Call2>: <Reg8: 19, Reg8: 20, Reg8: 3, Reg8: 19>
051f 0000051f: <PutNewOwnByIdShort>: <Reg8: 16, Reg8: 19, string_id: 98>  # String: 'children' (Identifier)
0523 00000523: <Call3>: <Reg8: 16, Reg8: 18, Reg8: 3, Reg8: 17, Reg8: 16>
0529 00000529: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 16, string_id: 98>  # String: 'children' (Identifier)
052d 0000052d: <Call3>: <Reg8: 13, Reg8: 15, Reg8: 3, Reg8: 14, Reg8: 13>
0533 00000533: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 13, string_id: 98>  # String: 'children' (Identifier)
0537 00000537: <Call3>: <Reg8: 8, Reg8: 11, Reg8: 3, Reg8: 12, Reg8: 10>
053d 0000053d: <Jmp>: <Addr8: 19>  # Address: 00000550
053f 0000053f: <LoadFromEnvironment>: <Reg8: 9, Reg8: 9, UInt8: 7>
0543 00000543: <GetByIdShort>: <Reg8: 10, Reg8: 9, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0548 00000548: <NewObject>: <Reg8: 9>
054a 0000054a: <Call3>: <Reg8: 8, Reg8: 11, Reg8: 3, Reg8: 10, Reg8: 9>
0550 00000550: <PutOwnByIndex>: <Reg8: 7, Reg8: 8, UInt8: 1>
0554 00000554: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 98>  # String: 'children' (Identifier)
0558 00000558: <Call3>: <Reg8: 4, Reg8: 6, Reg8: 3, Reg8: 5, Reg8: 4>
055e 0000055e: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
0562 00000562: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
0568 00000568: <Ret>: <Reg8: 0>
```

### Function 5079 — retained listing (appcheckinspect.out)

```text
5079 0x3f26dd 29 initializeAppCheck
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12039 — retained listing (blinkrefresh.out)

```text
12039 0x365e8e 4 authenticate
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 12050 — retained listing (blinkmore.out)

```text
12050 0x4c8cc4 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12051>  # Function: [#12051  of 9 bytes]: 3 params @ offset 0x004c8ce9
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12053>  # Function: [#12053 signInMethod of 29 bytes]: 3 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12051 — retained listing (blinkmore.out)

```text
12051 0x4c8ce9 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12052>  # Function: [#12052 ?anon_0_ of 397 bytes]: 3 params @ offset 0x004c8cf2
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12053 — retained listing (blinkauth.out)

```text
12053 0x3f26dd 29 signInMethod
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12054 — retained listing (blinkmore.out)

```text
12054 0x4c8e7f 15 
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 12>
0007 00000007: <LoadConstUndefined>: <Reg8: 0>
0009 00000009: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 0>
000d 0000000d: <Ret>: <Reg8: 0>
```

### Function 12055 — retained listing (blinkmore.out)

```text
12055 0x4c8e8e 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12056>  # Function: [#12056  of 9 bytes]: 1 params @ offset 0x004c8eb3
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12058>  # Function: [#12058 registerDeviceTokenIfPermitted of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12056 — retained listing (blinkmore.out)

```text
12056 0x4c8eb3 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12057>  # Function: [#12057 ?anon_0_ of 164 bytes]: 1 params @ offset 0x004c8ebc
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12057 — retained listing (blinkmore.out)

```text
12057 0x4c8ebc 164 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrueLong>: <Addr32: 157, Reg8: 1>  # Address: 000000a1
000a 0000000a: <LoadConstUndefined>: <Reg8: 1>
000c 0000000c: <LoadConstUndefined>: <Reg8: 4>
000e 0000000e: <GetEnvironment>: <Reg8: 3, UInt8: 3>
0011 00000011: <LoadFromEnvironment>: <Reg8: 2, Reg8: 3, UInt8: 5>
0015 00000015: <GetByIdShort>: <Reg8: 2, Reg8: 2, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
001a 0000001a: <Call1>: <Reg8: 5, Reg8: 2, Reg8: 1>
001e 0000001e: <GetById>: <Reg8: 2, Reg8: 5, UInt8: 2, string_id: 42476>  # String: 'getToken' (Identifier)
0024 00000024: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 5>
0028 00000028: <SaveGenerator>: <Addr8: 4>  # Address: 0000002c
002a 0000002a: <Ret>: <Reg8: 2>
002c 0000002c: <ResumeGenerator>: <Reg8: 2, Reg8: 5>
002f 0000002f: <JmpTrue>: <Addr8: 106, Reg8: 5>  # Address: 00000099
0032 00000032: <Mov>: <Reg8: 4, Reg8: 2>
0035 00000035: <JmpFalse>: <Addr8: 95, Reg8: 2>  # Address: 00000094
0038 00000038: <LoadFromEnvironment>: <Reg8: 6, Reg8: 3, UInt8: 0>
003c 0000003c: <LoadFromEnvironment>: <Reg8: 7, Reg8: 3, UInt8: 1>
0040 00000040: <LoadConstUInt8>: <Reg8: 5, UInt8: 15>
0043 00000043: <GetByVal>: <Reg8: 5, Reg8: 7, Reg8: 5>
0047 00000047: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 1, Reg8: 5>
004c 0000004c: <GetById>: <Reg8: 7, Reg8: 5, UInt8: 3, string_id: 46052>  # String: 'postMethod' (Identifier)
0052 00000052: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 9>
0056 00000056: <GetByIdShort>: <Reg8: 3, Reg8: 3, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
005b 0000005b: <GetById>: <Reg8: 11, Reg8: 3, UInt8: 4, string_id: 43774>  # String: 'deviceTokens' (Identifier)
0061 00000061: <NewObject>: <Reg8: 3>
0063 00000063: <PutNewOwnById>: <Reg8: 3, Reg8: 4, string_id: 43773>  # String: 'deviceToken' (Identifier)
0068 00000068: <LoadConstString>: <Reg8: 4, string_id: 34784>  # String: 'android' (Identifier)
006c 0000006c: <PutNewOwnById>: <Reg8: 3, Reg8: 4, string_id: 43238>  # String: 'operatingSystem' (Identifier)
0071 00000071: <NewArray>: <Reg8: 5, UInt16: 1>
0075 00000075: <PutOwnByIndex>: <Reg8: 5, Reg8: 3, UInt8: 0>
0079 00000079: <LoadConstString>: <Reg8: 9, string_id: 13859>  # String: 'Device registration for Push notification' (String)
007d 0000007d: <LoadConstString>: <Reg8: 8, string_id: 49787>  # String: 'AuthContext' (Identifier)
0081 00000081: <LoadConstUndefined>: <Reg8: 12>
0083 00000083: <Mov>: <Reg8: 10, Reg8: 5>
0086 00000086: <Call>: <Reg8: 3, Reg8: 7, UInt8: 5>
008a 0000008a: <SaveGenerator>: <Addr8: 4>  # Address: 0000008e
008c 0000008c: <Ret>: <Reg8: 3>
008e 0000008e: <ResumeGenerator>: <Reg8: 3, Reg8: 4>
0091 00000091: <JmpTrue>: <Addr8: 5, Reg8: 4>  # Address: 00000096
0094 00000094: <Jmp>: <Addr8: 10>  # Address: 0000009e
0096 00000096: <CompleteGenerator>: <>
0097 00000097: <Ret>: <Reg8: 3>
0099 00000099: <CompleteGenerator>: <>
009a 0000009a: <Ret>: <Reg8: 2>
009c 0000009c: <Catch>: <Reg8: 2>
009e 0000009e: <CompleteGenerator>: <>
009f 0000009f: <Ret>: <Reg8: 1>
00a1 000000a1: <CompleteGenerator>: <>
00a2 000000a2: <Ret>: <Reg8: 0>
```

### Function 12058 — retained listing (blinkmore.out)

```text
12058 0x3f26dd 29 registerDeviceTokenIfPermitted
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12059 — retained listing (blinkmore.out)

```text
12059 0x4c8f60 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12060>  # Function: [#12060  of 9 bytes]: 1 params @ offset 0x004c8f85
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12064>  # Function: [#12064 getToken of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12060 — retained listing (blinkmore.out)

```text
12060 0x4c8f85 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12061>  # Function: [#12061 ?anon_0_ of 383 bytes]: 1 params @ offset 0x004c8f8e
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12061 — retained listing (blinkmore.out)

```text
12061 0x4c8f8e 383 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <CreateEnvironment>: <Reg8: 5>
0003 00000003: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0006 00000006: <JmpTrueLong>: <Addr32: 374, Reg8: 1>  # Address: 0000017c
000c 0000000c: <GetEnvironment>: <Reg8: 3, UInt8: 3>
000f 0000000f: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 0>
0013 00000013: <LoadFromEnvironment>: <Reg8: 2, Reg8: 3, UInt8: 1>
0017 00000017: <LoadConstUInt8>: <Reg8: 1, UInt8: 12>
001a 0000001a: <GetByVal>: <Reg8: 2, Reg8: 2, Reg8: 1>
001e 0000001e: <LoadConstUndefined>: <Reg8: 1>
0020 00000020: <Call2>: <Reg8: 2, Reg8: 4, Reg8: 1, Reg8: 2>
0025 00000025: <GetById>: <Reg8: 4, Reg8: 2, UInt8: 1, string_id: 41010>  # String: 'useAuthStore' (Identifier)
002b 0000002b: <GetById>: <Reg8: 2, Reg8: 4, UInt8: 2, string_id: 47200>  # String: 'getState' (Identifier)
0031 00000031: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 4>
0035 00000035: <GetById>: <Reg8: 8, Reg8: 2, UInt8: 3, string_id: 34736>  # String: 'user' (Identifier)
003b 0000003b: <GetById>: <Reg8: 4, Reg8: 2, UInt8: 4, string_id: 51321>  # String: 'accessToken' (Identifier)
0041 00000041: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 5, string_id: 47335>  # String: 'refreshToken' (Identifier)
0047 00000047: <GetById>: <Reg8: 10, Reg8: 2, UInt8: 6, string_id: 50109>  # String: 'idToken' (Identifier)
004d 0000004d: <JStrictEqual>: <Addr8: 18, Reg8: 4, Reg8: 1>  # Address: 0000005f
0051 00000051: <LoadConstString>: <Reg8: 2, string_id: 33288>  # String: '' (Identifier)
0055 00000055: <JStrictEqual>: <Addr8: 10, Reg8: 4, Reg8: 2>  # Address: 0000005f
0059 00000059: <LoadConstNull>: <Reg8: 9>
005b 0000005b: <JStrictNotEqual>: <Addr8: 88, Reg8: 4, Reg8: 9>  # Address: 000000b3
005f 0000005f: <GetEnvironment>: <Reg8: 2, UInt8: 2>
0062 00000062: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 1>
0066 00000066: <LoadConstString>: <Reg8: 11, string_id: 33288>  # String: '' (Identifier)
006a 0000006a: <PutById>: <Reg8: 7, Reg8: 11, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
0070 00000070: <LoadFromEnvironment>: <Reg8: 12, Reg8: 2, UInt8: 6>
0074 00000074: <NewObject>: <Reg8: 7>
0076 00000076: <Call2>: <Reg8: 7, Reg8: 12, Reg8: 1, Reg8: 7>
007b 0000007b: <LoadFromEnvironment>: <Reg8: 12, Reg8: 2, UInt8: 9>
007f 0000007f: <NewObject>: <Reg8: 7>
0081 00000081: <Call2>: <Reg8: 7, Reg8: 12, Reg8: 1, Reg8: 7>
0086 00000086: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 5>
008a 0000008a: <Call2>: <Reg8: 7, Reg8: 7, Reg8: 1, Reg8: 11>
008f 0000008f: <LoadFromEnvironment>: <Reg8: 11, Reg8: 2, UInt8: 2>
0093 00000093: <LoadConstFalse>: <Reg8: 7>
0095 00000095: <PutById>: <Reg8: 11, Reg8: 7, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
009b 0000009b: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 15>
009f 0000009f: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 1>
00a3 000000a3: <SaveGenerator>: <Addr8: 4>  # Address: 000000a7
00a5 000000a5: <Ret>: <Reg8: 2>
00a7 000000a7: <ResumeGenerator>: <Reg8: 2, Reg8: 7>
00aa 000000aa: <JmpFalseLong>: <Addr32: 207, Reg8: 7>  # Address: 00000179
00b0 000000b0: <CompleteGenerator>: <>
00b1 000000b1: <Ret>: <Reg8: 2>
00b3 000000b3: <GetEnvironment>: <Reg8: 2, UInt8: 2>
00b6 000000b6: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 1>
00ba 000000ba: <PutById>: <Reg8: 7, Reg8: 4, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
00c0 000000c0: <NewObject>: <Reg8: 7>
00c2 000000c2: <PutNewOwnById>: <Reg8: 7, Reg8: 10, string_id: 50109>  # String: 'idToken' (Identifier)
00c7 000000c7: <PutNewOwnById>: <Reg8: 7, Reg8: 6, string_id: 47335>  # String: 'refreshToken' (Identifier)
00cc 000000cc: <PutNewOwnById>: <Reg8: 7, Reg8: 4, string_id: 34739>  # String: 'token' (Identifier)
00d1 000000d1: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 6>
00d5 000000d5: <Call2>: <Reg8: 6, Reg8: 6, Reg8: 1, Reg8: 7>
00da 000000da: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 5>
00de 000000de: <GetByIdShort>: <Reg8: 6, Reg8: 8, UInt8: 7, string_id: 119>  # String: 'id' (Identifier)
00e3 000000e3: <JNotEqual>: <Addr8: 10, Reg8: 6, Reg8: 9>  # Address: 000000ed
00e7 000000e7: <GetById>: <Reg8: 6, Reg8: 8, UInt8: 8, string_id: 35322>  # String: 'sub' (Identifier)
00ed 000000ed: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 1, Reg8: 6>
00f2 000000f2: <LoadFromEnvironment>: <Reg8: 8, Reg8: 3, UInt8: 0>
00f6 000000f6: <LoadFromEnvironment>: <Reg8: 7, Reg8: 3, UInt8: 1>
00fa 000000fa: <LoadConstUInt8>: <Reg8: 6, UInt8: 16>
00fd 000000fd: <GetByVal>: <Reg8: 7, Reg8: 7, Reg8: 6>
0101 00000101: <Call2>: <Reg8: 7, Reg8: 8, Reg8: 1, Reg8: 7>
0106 00000106: <GetById>: <Reg8: 7, Reg8: 7, UInt8: 9, string_id: 53541>  # String: 'isUserDriver' (Identifier)
010c 0000010c: <Call2>: <Reg8: 7, Reg8: 7, Reg8: 1, Reg8: 4>
0111 00000111: <JmpFalse>: <Addr8: 41, Reg8: 7>  # Address: 0000013a
0114 00000114: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 19>
0118 00000118: <Call1>: <Reg8: 9, Reg8: 7, Reg8: 1>
011c 0000011c: <GetByIdShort>: <Reg8: 8, Reg8: 9, UInt8: 10, string_id: 238>  # String: 'then' (Identifier)
0121 00000121: <CreateClosure>: <Reg8: 7, Reg8: 5, function_id: 12062>  # Function: [#12062  of 4 bytes]: 1 params @ offset 0x00365e8e
0126 00000126: <Call2>: <Reg8: 8, Reg8: 8, Reg8: 9, Reg8: 7>
012b 0000012b: <GetByIdShort>: <Reg8: 7, Reg8: 8, UInt8: 11, string_id: 95>  # String: 'catch' (Identifier)
0130 00000130: <CreateClosure>: <Reg8: 5, Reg8: 5, function_id: 12063>  # Function: [#12063  of 4 bytes]: 2 params @ offset 0x00365e8e
0135 00000135: <Call2>: <Reg8: 5, Reg8: 7, Reg8: 8, Reg8: 5>
013a 0000013a: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 2>
013e 0000013e: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 12, string_id: 105>  # String: 'current' (Identifier)
0143 00000143: <JmpTrue>: <Addr8: 54, Reg8: 5>  # Address: 00000179
0146 00000146: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 2>
014a 0000014a: <LoadConstTrue>: <Reg8: 5>
014c 0000014c: <PutById>: <Reg8: 7, Reg8: 5, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
0152 00000152: <LoadFromEnvironment>: <Reg8: 5, Reg8: 3, UInt8: 0>
0156 00000156: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 1>
015a 0000015a: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 6>
015e 0000015e: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 1, Reg8: 3>
0163 00000163: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 13, string_id: 52372>  # String: 'isUserGuest' (Identifier)
0169 00000169: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 1, Reg8: 4>
016e 0000016e: <JmpTrue>: <Addr8: 11, Reg8: 3>  # Address: 00000179
0171 00000171: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 11>
0175 00000175: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 1>
0179 00000179: <CompleteGenerator>: <>
017a 0000017a: <Ret>: <Reg8: 1>
017c 0000017c: <CompleteGenerator>: <>
017d 0000017d: <Ret>: <Reg8: 0>
```

### Function 12062 — retained listing (blinkmore.out)

```text
12062 0x365e8e 4 
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 12064 — retained listing (blinkrefresh.out)

```text
12064 0x3f26dd 29 getToken
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12065 — retained listing (blinkrefresh.out)

```text
12065 0x4c910d 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12066>  # Function: [#12066  of 9 bytes]: 1 params @ offset 0x004c9132
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12071>  # Function: [#12071 revokeTokenByApi of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12066 — retained listing (blinkrefresh.out)

```text
12066 0x4c9132 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12067>  # Function: [#12067 ?anon_0_ of 169 bytes]: 1 params @ offset 0x004c913b
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12067 — retained listing (blinkrefresh.out)

```text
12067 0x4c913b 169 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <CreateEnvironment>: <Reg8: 1>
0003 00000003: <ResumeGenerator>: <Reg8: 0, Reg8: 2>
0006 00000006: <JmpTrueLong>: <Addr32: 160, Reg8: 2>  # Address: 000000a6
000c 0000000c: <LoadConstUndefined>: <Reg8: 6>
000e 0000000e: <StoreNPToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 6>
0012 00000012: <GetEnvironment>: <Reg8: 2, UInt8: 3>
0015 00000015: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 0>
0019 00000019: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 1>
001d 0000001d: <LoadConstUInt8>: <Reg8: 3, UInt8: 12>
0020 00000020: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0024 00000024: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 6, Reg8: 3>
0029 00000029: <GetById>: <Reg8: 7, Reg8: 3, UInt8: 1, string_id: 41010>  # String: 'useAuthStore' (Identifier)
002f 0000002f: <GetById>: <Reg8: 3, Reg8: 7, UInt8: 2, string_id: 47200>  # String: 'getState' (Identifier)
0035 00000035: <Call1>: <Reg8: 3, Reg8: 3, Reg8: 7>
0039 00000039: <GetById>: <Reg8: 7, Reg8: 3, UInt8: 3, string_id: 47335>  # String: 'refreshToken' (Identifier)
003f 0000003f: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 4, string_id: 50109>  # String: 'idToken' (Identifier)
0045 00000045: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 3>
0049 00000049: <LoadConstUInt8>: <Reg8: 3, UInt8: 15>
004c 0000004c: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0050 00000050: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 6, Reg8: 3>
0055 00000055: <GetById>: <Reg8: 5, Reg8: 3, UInt8: 5, string_id: 49291>  # String: 'postRevokeTokenByApi' (Identifier)
005b 0000005b: <LoadConstString>: <Reg8: 4, string_id: 17928>  # String: 'Logout' (String)
005f 0000005f: <LoadConstString>: <Reg8: 3, string_id: 49787>  # String: 'AuthContext' (Identifier)
0063 00000063: <Call4>: <Reg8: 4, Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 3, Reg8: 7>
006a 0000006a: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 6, string_id: 238>  # String: 'then' (Identifier)
006f 0000006f: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 3>
0073 00000073: <GetByIdShort>: <Reg8: 5, Reg8: 2, UInt8: 7, string_id: 122>  # String: 'default' (Identifier)
0078 00000078: <CreateGeneratorClosure>: <Reg8: 2, Reg8: 1, function_id: 12068>  # Function: [#12068  of 9 bytes]: 1 params @ offset 0x004c91e4
007d 0000007d: <Call2>: <Reg8: 2, Reg8: 5, Reg8: 6, Reg8: 2>
0082 00000082: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 2>
0087 00000087: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 8, string_id: 95>  # String: 'catch' (Identifier)
008c 0000008c: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 12070>  # Function: [#12070  of 4 bytes]: 2 params @ offset 0x00372075
0091 00000091: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
0096 00000096: <SaveGenerator>: <Addr8: 4>  # Address: 0000009a
0098 00000098: <Ret>: <Reg8: 1>
009a 0000009a: <ResumeGenerator>: <Reg8: 1, Reg8: 2>
009d 0000009d: <JmpTrue>: <Addr8: 6, Reg8: 2>  # Address: 000000a3
00a0 000000a0: <CompleteGenerator>: <>
00a1 000000a1: <Ret>: <Reg8: 1>
00a3 000000a3: <CompleteGenerator>: <>
00a4 000000a4: <Ret>: <Reg8: 1>
00a6 000000a6: <CompleteGenerator>: <>
00a7 000000a7: <Ret>: <Reg8: 0>
```

### Function 12068 — retained listing (blinkrefresh.out)

```text
12068 0x4c91e4 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12069>  # Function: [#12069 ?anon_0_ of 268 bytes]: 1 params @ offset 0x004c91ed
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12069 — retained listing (blinkrefresh.out)

```text
12069 0x4c91ed 268 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrueLong>: <Addr32: 261, Reg8: 1>  # Address: 00000109
000a 0000000a: <GetEnvironment>: <Reg8: 3, UInt8: 5>
000d 0000000d: <LoadFromEnvironment>: <Reg8: 2, Reg8: 3, UInt8: 0>
0011 00000011: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 1>
0015 00000015: <LoadConstUInt8>: <Reg8: 1, UInt8: 17>
0018 00000018: <GetByVal>: <Reg8: 1, Reg8: 4, Reg8: 1>
001c 0000001c: <LoadConstUndefined>: <Reg8: 5>
001e 0000001e: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 5, Reg8: 1>
0023 00000023: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 51994>  # String: 'clearAsyncStorageExceptKeys' (Identifier)
0029 00000029: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 5>
002d 0000002d: <SaveGenerator>: <Addr8: 4>  # Address: 00000031
002f 0000002f: <Ret>: <Reg8: 1>
0031 00000031: <ResumeGenerator>: <Reg8: 1, Reg8: 2>
0034 00000034: <JmpTrueLong>: <Addr32: 210, Reg8: 2>  # Address: 00000106
003a 0000003a: <GetEnvironment>: <Reg8: 2, UInt8: 4>
003d 0000003d: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 10>
0041 00000041: <Call1>: <Reg8: 4, Reg8: 4, Reg8: 5>
0045 00000045: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 1>
0049 00000049: <LoadConstNull>: <Reg8: 4>
004b 0000004b: <PutById>: <Reg8: 6, Reg8: 4, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
0051 00000051: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 5>
0055 00000055: <LoadConstString>: <Reg8: 6, string_id: 33288>  # String: '' (Identifier)
0059 00000059: <Call2>: <Reg8: 4, Reg8: 4, Reg8: 5, Reg8: 6>
005e 0000005e: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 4>
0062 00000062: <Call2>: <Reg8: 4, Reg8: 4, Reg8: 5, Reg8: 6>
0067 00000067: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 6>
006b 0000006b: <NewObject>: <Reg8: 4>
006d 0000006d: <Call2>: <Reg8: 4, Reg8: 7, Reg8: 5, Reg8: 4>
0072 00000072: <LoadFromEnvironment>: <Reg8: 7, Reg8: 2, UInt8: 7>
0076 00000076: <LoadConstFalse>: <Reg8: 4>
0078 00000078: <Call2>: <Reg8: 4, Reg8: 7, Reg8: 5, Reg8: 4>
007d 0000007d: <LoadFromEnvironment>: <Reg8: 4, Reg8: 2, UInt8: 17>
0081 00000081: <Call2>: <Reg8: 4, Reg8: 4, Reg8: 5, Reg8: 6>
0086 00000086: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 8>
008a 0000008a: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 2, string_id: 122>  # String: 'default' (Identifier)
008f 0000008f: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 3, string_id: 40397>  # String: 'IS_OKTA_ENABLED' (Identifier)
0095 00000095: <LoadConstString>: <Reg8: 4, string_id: 34601>  # String: 'true' (Identifier)
0099 00000099: <JStrictEqual>: <Addr8: 21, Reg8: 6, Reg8: 4>  # Address: 000000ae
009d 0000009d: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 8>
00a1 000000a1: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 2, string_id: 122>  # String: 'default' (Identifier)
00a6 000000a6: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 4, string_id: 37950>  # String: 'REDIRECT_URI' (Identifier)
00ac 000000ac: <Jmp>: <Addr8: 17>  # Address: 000000bd
00ae 000000ae: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 8>
00b2 000000b2: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 2, string_id: 122>  # String: 'default' (Identifier)
00b7 000000b7: <GetById>: <Reg8: 6, Reg8: 4, UInt8: 5, string_id: 37949>  # String: 'OKTA_REDIRECT_URI' (Identifier)
00bd 000000bd: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 0>
00c1 000000c1: <LoadFromEnvironment>: <Reg8: 7, Reg8: 3, UInt8: 1>
00c5 000000c5: <LoadConstUInt8>: <Reg8: 3, UInt8: 14>
00c8 000000c8: <GetByVal>: <Reg8: 3, Reg8: 7, Reg8: 3>
00cc 000000cc: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 5, Reg8: 3>
00d1 000000d1: <GetById>: <Reg8: 4, Reg8: 3, UInt8: 6, string_id: 34834>  # String: 'logout' (Identifier)
00d7 000000d7: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 0>
00db 000000db: <NewObject>: <Reg8: 2>
00dd 000000dd: <GetEnvironment>: <Reg8: 7, UInt8: 1>
00e0 000000e0: <LoadFromEnvironment>: <Reg8: 7, Reg8: 7, UInt8: 0>
00e4 000000e4: <PutNewOwnById>: <Reg8: 2, Reg8: 7, string_id: 50109>  # String: 'idToken' (Identifier)
00e9 000000e9: <PutNewOwnById>: <Reg8: 2, Reg8: 6, string_id: 53956>  # String: 'postLogoutRedirectUrl' (Identifier)
00ee 000000ee: <Call3>: <Reg8: 2, Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 2>
00f4 000000f4: <SaveGenerator>: <Addr8: 4>  # Address: 000000f8
00f6 000000f6: <Ret>: <Reg8: 2>
00f8 000000f8: <ResumeGenerator>: <Reg8: 2, Reg8: 3>
00fb 000000fb: <JmpTrue>: <Addr8: 8, Reg8: 3>  # Address: 00000103
00fe 000000fe: <LoadConstTrue>: <Reg8: 3>
0100 00000100: <CompleteGenerator>: <>
0101 00000101: <Ret>: <Reg8: 3>
0103 00000103: <CompleteGenerator>: <>
0104 00000104: <Ret>: <Reg8: 2>
0106 00000106: <CompleteGenerator>: <>
0107 00000107: <Ret>: <Reg8: 1>
0109 00000109: <CompleteGenerator>: <>
010a 0000010a: <Ret>: <Reg8: 0>
```

### Function 12070 — retained listing (blinkrefresh.out)

```text
12070 0x372075 4 
0000 00000000: <LoadConstFalse>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 12071 — retained listing (blinkrefresh.out)

```text
12071 0x3f26dd 29 revokeTokenByApi
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12072 — retained listing (blinkrefresh.out)

```text
12072 0x4c92f9 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12073>  # Function: [#12073  of 9 bytes]: 1 params @ offset 0x004c931e
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12075>  # Function: [#12075 signOutMethod of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12073 — retained listing (blinkrefresh.out)

```text
12073 0x4c931e 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12074>  # Function: [#12074 ?anon_0_ of 43 bytes]: 1 params @ offset 0x004c9327
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12074 — retained listing (blinkrefresh.out)

```text
12074 0x4c9327 43 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrue>: <Addr8: 36, Reg8: 1>  # Address: 00000028
0007 00000007: <GetEnvironment>: <Reg8: 1, UInt8: 2>
000a 0000000a: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 13>
000e 0000000e: <LoadConstUndefined>: <Reg8: 1>
0010 00000010: <Call1>: <Reg8: 1, Reg8: 2, Reg8: 1>
0014 00000014: <SaveGenerator>: <Addr8: 4>  # Address: 00000018
0016 00000016: <Ret>: <Reg8: 1>
0018 00000018: <ResumeGenerator>: <Reg8: 1, Reg8: 2>
001b 0000001b: <JmpTrue>: <Addr8: 6, Reg8: 2>  # Address: 00000021
001e 0000001e: <CompleteGenerator>: <>
001f 0000001f: <Ret>: <Reg8: 1>
0021 00000021: <CompleteGenerator>: <>
0022 00000022: <Ret>: <Reg8: 1>
0024 00000024: <Catch>: <Reg8: 1>
0026 00000026: <Throw>: <Reg8: 1>
0028 00000028: <CompleteGenerator>: <>
0029 00000029: <Ret>: <Reg8: 0>
```

### Function 12075 — retained listing (blinkrefresh.out)

```text
12075 0x3f26dd 29 signOutMethod
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 12076 — retained listing (blinkrefresh.out)

```text
12076 0x4c9352 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 12077>  # Function: [#12077  of 9 bytes]: 1 params @ offset 0x004c9377
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 12079>  # Function: [#12079 logoutOnTokenExpire of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 12077 — retained listing (blinkrefresh.out)

```text
12077 0x4c9377 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 12078>  # Function: [#12078 ?anon_0_ of 96 bytes]: 1 params @ offset 0x004c9380
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 12078 — retained listing (blinkrefresh.out)

```text
12078 0x4c9380 96 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrue>: <Addr8: 89, Reg8: 1>  # Address: 0000005d
0007 00000007: <GetEnvironment>: <Reg8: 1, UInt8: 3>
000a 0000000a: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 0>
000e 0000000e: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 1>
0012 00000012: <LoadConstUInt8>: <Reg8: 1, UInt8: 18>
0015 00000015: <GetByVal>: <Reg8: 1, Reg8: 3, Reg8: 1>
0019 00000019: <LoadConstUndefined>: <Reg8: 3>
001b 0000001b: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
0020 00000020: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 51996>  # String: 'clearCookieManager' (Identifier)
0026 00000026: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
002a 0000002a: <SaveGenerator>: <Addr8: 4>  # Address: 0000002e
002c 0000002c: <Ret>: <Reg8: 1>
002e 0000002e: <ResumeGenerator>: <Reg8: 1, Reg8: 2>
0031 00000031: <JmpTrue>: <Addr8: 41, Reg8: 2>  # Address: 0000005a
0034 00000034: <GetEnvironment>: <Reg8: 2, UInt8: 2>
0037 00000037: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 3>
003b 0000003b: <LoadConstTrue>: <Reg8: 4>
003d 0000003d: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 3, Reg8: 4>
0042 00000042: <LoadFromEnvironment>: <Reg8: 2, Reg8: 2, UInt8: 18>
0046 00000046: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 3>
004a 0000004a: <SaveGenerator>: <Addr8: 4>  # Address: 0000004e
004c 0000004c: <Ret>: <Reg8: 2>
004e 0000004e: <ResumeGenerator>: <Reg8: 2, Reg8: 4>
0051 00000051: <JmpTrue>: <Addr8: 6, Reg8: 4>  # Address: 00000057
0054 00000054: <CompleteGenerator>: <>
0055 00000055: <Ret>: <Reg8: 3>
0057 00000057: <CompleteGenerator>: <>
0058 00000058: <Ret>: <Reg8: 2>
005a 0000005a: <CompleteGenerator>: <>
005b 0000005b: <Ret>: <Reg8: 1>
005d 0000005d: <CompleteGenerator>: <>
005e 0000005e: <Ret>: <Reg8: 0>
```

### Function 12079 — retained listing (blinkauth.out)

```text
12079 0x3f26dd 29 logoutOnTokenExpire
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 13201 — retained listing (blinkextra.out)

```text
13201 0x4e13b6 43 
0000 00000000: <CreateEnvironment>: <Reg8: 2>
0002 00000002: <LoadParam>: <Reg8: 0, UInt8: 1>
0005 00000005: <StoreToEnvironment>: <Reg8: 2, UInt8: 0, Reg8: 0>
0009 00000009: <GetGlobalObject>: <Reg8: 0>
000b 0000000b: <TryGetById>: <Reg8: 4, Reg8: 0, UInt8: 1, string_id: 224>  # String: 'setTimeout' (Identifier)
0011 00000011: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0014 00000014: <LoadFromEnvironment>: <Reg8: 3, Reg8: 0, UInt8: 0>
0018 00000018: <LoadConstUndefined>: <Reg8: 0>
001a 0000001a: <CreateClosure>: <Reg8: 1, Reg8: 2, function_id: 13202>  # Function: [#13202  of 35 bytes]: 1 params @ offset 0x004e13e1
001f 0000001f: <Call3>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1, Reg8: 3>
0025 00000025: <StoreToEnvironment>: <Reg8: 2, UInt8: 1, Reg8: 1>
0029 00000029: <Ret>: <Reg8: 0>
```

### Function 13202 — retained listing (blinkextra.out)

```text
13202 0x4e13e1 35 
0000 00000000: <GetGlobalObject>: <Reg8: 0>
0002 00000002: <TryGetById>: <Reg8: 3, Reg8: 0, UInt8: 1, string_id: 34217>  # String: 'clearTimeout' (Identifier)
0008 00000008: <GetEnvironment>: <Reg8: 1, UInt8: 0>
000b 0000000b: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 1>
000f 0000000f: <LoadConstUndefined>: <Reg8: 0>
0011 00000011: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 2>
0016 00000016: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 0>
001a 0000001a: <LoadConstNull>: <Reg8: 1>
001c 0000001c: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 0, Reg8: 1>
0021 00000021: <Ret>: <Reg8: 0>
```

### Function 13204 — retained listing (blinklast.out)

```text
13204 0x4e14af 61 
0000 00000000: <CreateEnvironment>: <Reg8: 1>
0002 00000002: <LoadParam>: <Reg8: 0, UInt8: 1>
0005 00000005: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 0>
0009 00000009: <NewObjectWithBuffer>: <Reg8: 0, UInt16: 9, UInt16: 5, UInt16: 907, UInt16: 32229>  # Object: {'accessToken': null, 'refreshToken': null, 'idToken': null, 'user': null, 'isLoading': false}
0013 00000013: <CreateClosure>: <Reg8: 2, Reg8: 1, function_id: 13205>  # Function: [#13205 setTokens of 42 bytes]: 4 params @ offset 0x004e14ec
0018 00000018: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 37248>  # String: 'setTokens' (Identifier)
001d 0000001d: <CreateClosure>: <Reg8: 2, Reg8: 1, function_id: 13206>  # Function: [#13206 setUser of 26 bytes]: 2 params @ offset 0x004e1516
0022 00000022: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 33358>  # String: 'setUser' (Identifier)
0027 00000027: <CreateClosure>: <Reg8: 2, Reg8: 1, function_id: 13207>  # Function: [#13207 clearAndLogout of 59 bytes]: 1 params @ offset 0x004e1530
002c 0000002c: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 51993>  # String: 'clearAndLogout' (Identifier)
0031 00000031: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 13208>  # Function: [#13208 setIsLoading of 26 bytes]: 2 params @ offset 0x004e156b
0036 00000036: <PutNewOwnById>: <Reg8: 0, Reg8: 1, string_id: 41581>  # String: 'setIsLoading' (Identifier)
003b 0000003b: <Ret>: <Reg8: 0>
```

### Function 13206 — retained listing (blinklast.out)

```text
13206 0x4e1516 26 setUser
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
0007 00000007: <NewObject>: <Reg8: 1>
0009 00000009: <LoadParam>: <Reg8: 0, UInt8: 1>
000c 0000000c: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 34736>  # String: 'user' (Identifier)
0011 00000011: <LoadConstUndefined>: <Reg8: 0>
0013 00000013: <Call2>: <Reg8: 0, Reg8: 2, Reg8: 0, Reg8: 1>
0018 00000018: <Ret>: <Reg8: 0>
```

### Function 13207 — retained listing (blinklast.out)

```text
13207 0x4e1530 59 clearAndLogout
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 1>
0003 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
0007 00000007: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 1>
000b 0000000b: <LoadConstUInt8>: <Reg8: 0, UInt8: 2>
000e 0000000e: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 0>
0012 00000012: <LoadConstUndefined>: <Reg8: 0>
0014 00000014: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 0, Reg8: 1>
0019 00000019: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 41829>  # String: 'resetVehicleHealthGuard' (Identifier)
001f 0000001f: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 0>
0023 00000023: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0026 00000026: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 0>
002a 0000002a: <NewObjectWithBuffer>: <Reg8: 1, UInt16: 4, UInt16: 4, UInt16: 27447, UInt16: 161>  # Object: {'idToken': null, 'accessToken': null, 'refreshToken': null, 'user': null}
0034 00000034: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 0, Reg8: 1>
0039 00000039: <Ret>: <Reg8: 0>
```

### Function 13208 — retained listing (blinkextra.out)

```text
13208 0x4e156b 26 setIsLoading
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
0007 00000007: <NewObject>: <Reg8: 1>
0009 00000009: <LoadParam>: <Reg8: 0, UInt8: 1>
000c 0000000c: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 53432>  # String: 'isLoading' (Identifier)
0011 00000011: <LoadConstUndefined>: <Reg8: 0>
0013 00000013: <Call2>: <Reg8: 0, Reg8: 2, Reg8: 0, Reg8: 1>
0018 00000018: <Ret>: <Reg8: 0>
```

### Function 13209 — retained listing (blinkextra.out)

```text
13209 0x4e1585 33 
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
0007 00000007: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 1>
000b 0000000b: <LoadConstUInt8>: <Reg8: 0, UInt8: 3>
000e 0000000e: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 0>
0012 00000012: <LoadConstUndefined>: <Reg8: 0>
0014 00000014: <Call2>: <Reg8: 0, Reg8: 2, Reg8: 0, Reg8: 1>
0019 00000019: <GetById>: <Reg8: 0, Reg8: 0, UInt8: 1, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
001f 0000001f: <Ret>: <Reg8: 0>
```

### Function 13637 — retained listing (appcheckinspect.out)

```text
13637 0x4ea0a1 339 getAppCheckErrorMeaning
0000 00000000: <LoadConstUndefined>: <Reg8: 4>
0002 00000002: <LoadConstUndefined>: <Reg8: 0>
0004 00000004: <GetArgumentsLength>: <Reg8: 2, Reg8: 0>
0007 00000007: <LoadConstZero>: <Reg8: 1>
0009 00000009: <Greater>: <Reg8: 2, Reg8: 2, Reg8: 1>
000d 0000000d: <LoadConstString>: <Reg8: 5, string_id: 33288>  # String: '' (Identifier)
0011 00000011: <Mov>: <Reg8: 6, Reg8: 5>
0014 00000014: <JmpFalse>: <Addr8: 18, Reg8: 2>  # Address: 00000026
0017 00000017: <GetArgumentsPropByVal>: <Reg8: 2, Reg8: 1, Reg8: 0>
001b 0000001b: <Mov>: <Reg8: 6, Reg8: 5>
001e 0000001e: <JStrictEqual>: <Addr8: 8, Reg8: 2, Reg8: 4>  # Address: 00000026
0022 00000022: <GetArgumentsPropByVal>: <Reg8: 6, Reg8: 1, Reg8: 0>
0026 00000026: <GetArgumentsLength>: <Reg8: 2, Reg8: 0>
0029 00000029: <LoadConstUInt8>: <Reg8: 1, UInt8: 1>
002c 0000002c: <Greater>: <Reg8: 2, Reg8: 2, Reg8: 1>
0030 00000030: <Mov>: <Reg8: 3, Reg8: 5>
0033 00000033: <JmpFalse>: <Addr8: 18, Reg8: 2>  # Address: 00000045
0036 00000036: <GetArgumentsPropByVal>: <Reg8: 2, Reg8: 1, Reg8: 0>
003a 0000003a: <Mov>: <Reg8: 3, Reg8: 5>
003d 0000003d: <JStrictEqual>: <Addr8: 8, Reg8: 2, Reg8: 4>  # Address: 00000045
0041 00000041: <GetArgumentsPropByVal>: <Reg8: 3, Reg8: 1, Reg8: 0>
0045 00000045: <LoadConstNull>: <Reg8: 0>
0047 00000047: <JEqual>: <Addr8: 24, Reg8: 6, Reg8: 0>  # Address: 0000005f
004b 0000004b: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 1, string_id: 153>  # String: 'includes' (Identifier)
0050 00000050: <LoadConstString>: <Reg8: 2, string_id: 7163>  # String: 'API_KEY_ANDROID_APP_BLOCKED' (String)
0054 00000054: <Call2>: <Reg8: 2, Reg8: 5, Reg8: 6, Reg8: 2>
0059 00000059: <JmpTrueLong>: <Addr32: 238, Reg8: 2>  # Address: 00000147
005f 0000005f: <JEqual>: <Addr8: 24, Reg8: 6, Reg8: 0>  # Address: 00000077
0063 00000063: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 1, string_id: 153>  # String: 'includes' (Identifier)
0068 00000068: <LoadConstString>: <Reg8: 2, string_id: 20085>  # String: 'Requests from this Android client application' (String)
006c 0000006c: <Call2>: <Reg8: 2, Reg8: 5, Reg8: 6, Reg8: 2>
0071 00000071: <JmpTrueLong>: <Addr32: 214, Reg8: 2>  # Address: 00000147
0077 00000077: <JEqual>: <Addr8: 24, Reg8: 6, Reg8: 0>  # Address: 0000008f
007b 0000007b: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 1, string_id: 153>  # String: 'includes' (Identifier)
0080 00000080: <LoadConstString>: <Reg8: 2, string_id: 13508>  # String: 'PERMISSION_DENIED' (String)
0084 00000084: <Call2>: <Reg8: 2, Reg8: 5, Reg8: 6, Reg8: 2>
0089 00000089: <JmpTrueLong>: <Addr32: 190, Reg8: 2>  # Address: 00000147
008f 0000008f: <Eq>: <Reg8: 2, Reg8: 6, Reg8: 0>
0093 00000093: <LoadConstUndefined>: <Reg8: 0>
0095 00000095: <JmpTrue>: <Addr8: 28, Reg8: 2>  # Address: 000000b1
0098 00000098: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 34039>  # String: 'match' (Identifier)
009e 0000009e: <CreateRegExp>: <Reg8: 2, string_id: 2916, string_id: 33288, UInt32: 292>  # String: 'Integrity API error \\((-?\\d+)\\)' (String)  # String: '' (Identifier)
00ac 000000ac: <Call2>: <Reg8: 0, Reg8: 5, Reg8: 6, Reg8: 2>
00b1 000000b1: <JmpTrue>: <Addr8: 28, Reg8: 0>  # Address: 000000cd
00b4 000000b4: <NewObjectWithBuffer>: <Reg8: 2, UInt16: 4, UInt16: 4, UInt16: 27481, UInt16: 41923>  # Object: {'code': null, 'reason': 'ANDROID_APPCHECK_ERROR', 'meaning': 'Android AppCheck failed — no Play Integrity code found.', 'actions': 'Check Play Services, SHA fingerprint, and Firebase AppCheck config.'}
00be 000000be: <JmpTrue>: <Addr8: 7, Reg8: 3>  # Address: 000000c5
00c1 000000c1: <LoadConstString>: <Reg8: 3, string_id: 40090>  # String: 'UNKNOWN' (Identifier)
00c5 000000c5: <PutById>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 100>  # String: 'code' (Identifier)
00cb 000000cb: <Ret>: <Reg8: 2>
00cd 000000cd: <GetByVal>: <Reg8: 5, Reg8: 0, Reg8: 1>
00d1 000000d1: <GetEnvironment>: <Reg8: 0, UInt8: 0>
00d4 000000d4: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 7>
00d8 000000d8: <GetByVal>: <Reg8: 1, Reg8: 0, Reg8: 5>
00dc 000000dc: <NewObject>: <Reg8: 0>
00de 000000de: <GetGlobalObject>: <Reg8: 2>
00e0 000000e0: <TryGetById>: <Reg8: 3, Reg8: 2, UInt8: 3, string_id: 26>  # String: 'Number' (Identifier)
00e6 000000e6: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 5>
00eb 000000eb: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 3, string_id: 100>  # String: 'code' (Identifier)
00ef 000000ef: <JmpTrue>: <Addr8: 53, Reg8: 1>  # Address: 00000124
00f2 000000f2: <LoadConstString>: <Reg8: 3, string_id: 13463>  # String: 'UNKNOWN_INTEGRITY_CODE' (String)
00f6 000000f6: <PutNewOwnById>: <Reg8: 0, Reg8: 3, string_id: 33461>  # String: 'reason' (Identifier)
00fb 000000fb: <TryGetById>: <Reg8: 2, Reg8: 2, UInt8: 4, string_id: 23>  # String: 'HermesInternal' (Identifier)
0101 00000101: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 5, string_id: 107>  # String: 'concat' (Identifier)
0106 00000106: <LoadConstString>: <Reg8: 3, string_id: 21484>  # String: 'Unrecognised Play Integrity error code ' (String)
010a 0000010a: <LoadConstString>: <Reg8: 2, string_id: 576>  # String: '.' (String)
010e 0000010e: <Call3>: <Reg8: 2, Reg8: 4, Reg8: 3, Reg8: 5, Reg8: 2>
0114 00000114: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 33744>  # String: 'meaning' (Identifier)
0119 00000119: <LoadConstString>: <Reg8: 2, string_id: 12350>  # String: 'Check Play Integrity API docs for this code.' (String)
011d 0000011d: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 37951>  # String: 'actions' (Identifier)
0122 00000122: <Ret>: <Reg8: 0>
0124 00000124: <GetById>: <Reg8: 2, Reg8: 1, UInt8: 6, string_id: 33461>  # String: 'reason' (Identifier)
012a 0000012a: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 33461>  # String: 'reason' (Identifier)
012f 0000012f: <GetById>: <Reg8: 2, Reg8: 1, UInt8: 7, string_id: 33744>  # String: 'meaning' (Identifier)
0135 00000135: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 33744>  # String: 'meaning' (Identifier)
013a 0000013a: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 8, string_id: 37951>  # String: 'actions' (Identifier)
0140 00000140: <PutNewOwnById>: <Reg8: 0, Reg8: 1, string_id: 37951>  # String: 'actions' (Identifier)
0145 00000145: <Ret>: <Reg8: 0>
0147 00000147: <NewObjectWithBuffer>: <Reg8: 0, UInt16: 4, UInt16: 4, UInt16: 27481, UInt16: 41888>  # Object: {'code': 'API_KEY_BLOCKED', 'reason': 'API_KEY_ANDROID_APP_BLOCKED', 'meaning': 'This Android package is not in the allowed list for the Firebase API key.', 'actions': 'GCP Console → Credentials → API key → Android restrictions → add this package + SHA-1.'}
0151 00000151: <Ret>: <Reg8: 0>
```

### Function 13641 — retained listing (blinkextra.out)

```text
13641 0x365e8e 4 
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 13642 — retained listing (appcheckinspect.out)

```text
13642 0x3f26dd 29 getAppCheckToken
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 13666 — retained listing (blinkrefresh.out)

```text
13666 0x4ead3e 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 13667>  # Function: [#13667  of 9 bytes]: 4 params @ offset 0x004ead63
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 13671>  # Function: [#13671 retryWithDelay of 29 bytes]: 4 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 13667 — retained listing (blinkrefresh.out)

```text
13667 0x4ead63 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 13668>  # Function: [#13668 ?anon_0_ of 212 bytes]: 4 params @ offset 0x004ead6c
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 13668 — retained listing (blinkextra.out)

```text
13668 0x4ead6c 212 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <LoadParam>: <Reg8: 4, UInt8: 2>
0004 00000004: <CreateEnvironment>: <Reg8: 9>
0006 00000006: <ResumeGenerator>: <Reg8: 0, Reg8: 2>
0009 00000009: <JmpTrueLong>: <Addr32: 200, Reg8: 2>  # Address: 000000d1
000f 0000000f: <LoadParam>: <Reg8: 10, UInt8: 1>
0012 00000012: <Mov>: <Reg8: 11, Reg8: 4>
0015 00000015: <LoadParam>: <Reg8: 2, UInt8: 3>
0018 00000018: <StoreToEnvironment>: <Reg8: 9, UInt8: 0, Reg8: 2>
001c 0000001c: <LoadConstUndefined>: <Reg8: 3>
001e 0000001e: <LoadConstUndefined>: <Reg8: 13>
0020 00000020: <LoadConstZero>: <Reg8: 2>
0022 00000022: <LoadConstZero>: <Reg8: 12>
0024 00000024: <GetEnvironment>: <Reg8: 8, UInt8: 2>
0027 00000027: <LoadConstString>: <Reg8: 7, string_id: 10946>  # String: 'Blink_Recaptcha' (String)
002b 0000002b: <GetGlobalObject>: <Reg8: 6>
002d 0000002d: <JNotLessLong>: <Addr32: 156, Reg8: 2, Reg8: 4>  # Address: 000000c9
0034 00000034: <Mov>: <Reg8: 2, Reg8: 10>
0037 00000037: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 3>
003b 0000003b: <SaveGenerator>: <Addr8: 4>  # Address: 0000003f
003d 0000003d: <Ret>: <Reg8: 2>
003f 0000003f: <ResumeGenerator>: <Reg8: 2, Reg8: 4>
0042 00000042: <JmpTrue>: <Addr8: 17, Reg8: 4>  # Address: 00000053
0045 00000045: <Mov>: <Reg8: 13, Reg8: 2>
0048 00000048: <JmpTrue>: <Addr8: 5, Reg8: 2>  # Address: 0000004d
004b 0000004b: <Jmp>: <Addr8: 113>  # Address: 000000bc
004d 0000004d: <Mov>: <Reg8: 4, Reg8: 13>
0050 00000050: <CompleteGenerator>: <>
0051 00000051: <Ret>: <Reg8: 4>
0053 00000053: <CompleteGenerator>: <>
0054 00000054: <Ret>: <Reg8: 2>
0056 00000056: <Catch>: <Reg8: 1>
0058 00000058: <Mov>: <Reg8: 2, Reg8: 12>
005b 0000005b: <Inc>: <Reg8: 4, Reg8: 2>
005e 0000005e: <Mov>: <Reg8: 12, Reg8: 4>
0061 00000061: <Mov>: <Reg8: 2, Reg8: 11>
0064 00000064: <JGreaterEqual>: <Addr8: 107, Reg8: 4, Reg8: 2>  # Address: 000000cf
0068 00000068: <LoadFromEnvironment>: <Reg8: 4, Reg8: 8, UInt8: 10>
006c 0000006c: <NewObject>: <Reg8: 2>
006e 0000006e: <Mov>: <Reg8: 5, Reg8: 11>
0071 00000071: <PutNewOwnById>: <Reg8: 2, Reg8: 5, string_id: 42638>  # String: 'retries' (Identifier)
0076 00000076: <Mov>: <Reg8: 5, Reg8: 12>
0079 00000079: <PutNewOwnById>: <Reg8: 2, Reg8: 5, string_id: 33734>  # String: 'attempt' (Identifier)
007e 0000007e: <Call3>: <Reg8: 5, Reg8: 4, Reg8: 3, Reg8: 7, Reg8: 2>
0084 00000084: <GetByIdShort>: <Reg8: 4, Reg8: 5, UInt8: 1, string_id: 238>  # String: 'then' (Identifier)
0089 00000089: <CreateClosure>: <Reg8: 2, Reg8: 9, function_id: 13669>  # Function: [#13669  of 4 bytes]: 1 params @ offset 0x00365e8e
008e 0000008e: <Call2>: <Reg8: 2, Reg8: 4, Reg8: 5, Reg8: 2>
0093 00000093: <TryGetById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 33>  # String: 'Promise' (Identifier)
0099 00000099: <GetByIdShort>: <Reg8: 2, Reg8: 5, UInt8: 3, string_id: 165>  # String: 'prototype' (Identifier)
009e 0000009e: <CreateThis>: <Reg8: 4, Reg8: 2, Reg8: 5>
00a2 000000a2: <CreateClosure>: <Reg8: 15, Reg8: 9, function_id: 13670>  # Function: [#13670  of 28 bytes]: 2 params @ offset 0x0042611a
00a7 000000a7: <Mov>: <Reg8: 16, Reg8: 4>
00aa 000000aa: <Construct>: <Reg8: 2, Reg8: 5, UInt8: 2>
00ae 000000ae: <SelectObject>: <Reg8: 2, Reg8: 4, Reg8: 2>
00b2 000000b2: <SaveGenerator>: <Addr8: 4>  # Address: 000000b6
00b4 000000b4: <Ret>: <Reg8: 2>
00b6 000000b6: <ResumeGenerator>: <Reg8: 2, Reg8: 4>
00b9 000000b9: <JmpTrue>: <Addr8: 19, Reg8: 4>  # Address: 000000cc
00bc 000000bc: <Mov>: <Reg8: 5, Reg8: 12>
00bf 000000bf: <Mov>: <Reg8: 4, Reg8: 11>
00c2 000000c2: <JLessLong>: <Addr32: -142, Reg8: 5, Reg8: 4>  # Address: 00000034
00c9 000000c9: <CompleteGenerator>: <>
00ca 000000ca: <Ret>: <Reg8: 3>
00cc 000000cc: <CompleteGenerator>: <>
00cd 000000cd: <Ret>: <Reg8: 2>
00cf 000000cf: <Throw>: <Reg8: 1>
00d1 000000d1: <CompleteGenerator>: <>
00d2 000000d2: <Ret>: <Reg8: 0>
```

### Function 13669 — retained listing (blinkrefresh.out)

```text
13669 0x365e8e 4 
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 13670 — retained listing (blinkrefresh.out)

```text
13670 0x42611a 28 
0000 00000000: <GetGlobalObject>: <Reg8: 0>
0002 00000002: <TryGetById>: <Reg8: 3, Reg8: 0, UInt8: 1, string_id: 224>  # String: 'setTimeout' (Identifier)
0008 00000008: <GetEnvironment>: <Reg8: 0, UInt8: 0>
000b 0000000b: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
000f 0000000f: <LoadConstUndefined>: <Reg8: 1>
0011 00000011: <LoadParam>: <Reg8: 0, UInt8: 1>
0014 00000014: <Call3>: <Reg8: 0, Reg8: 3, Reg8: 1, Reg8: 0, Reg8: 2>
001a 0000001a: <Ret>: <Reg8: 0>
```

### Function 13690 — retained listing (appcheckinspect.out)

```text
13690 0x4eb4f1 578 initializeAppCheck
0000 00000000: <LoadParam>: <Reg8: 2, UInt8: 1>
0003 00000003: <LoadThisNS>: <Reg8: 0>
0005 00000005: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0008 00000008: <LoadFromEnvironment>: <Reg8: 6, Reg8: 1, UInt8: 0>
000c 0000000c: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 2>
0010 00000010: <LoadConstUInt8>: <Reg8: 5, UInt8: 12>
0013 00000013: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 5>
0017 00000017: <LoadConstUndefined>: <Reg8: 4>
0019 00000019: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
001e 0000001e: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 1, string_id: 43820>  # String: 'isOther' (Identifier)
0024 00000024: <LoadFromEnvironment>: <Reg8: 7, Reg8: 1, UInt8: 0>
0028 00000028: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 2>
002c 0000002c: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 5>
0030 00000030: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 4, Reg8: 3>
0035 00000035: <JmpTrueLong>: <Addr32: 388, Reg8: 6>  # Address: 000001b9
003b 0000003b: <GetById>: <Reg8: 7, Reg8: 3, UInt8: 2, string_id: 51429>  # String: 'isBoolean' (Identifier)
0041 00000041: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 3, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
0047 00000047: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
004c 0000004c: <JmpTrue>: <Addr8: 21, Reg8: 6>  # Address: 00000061
004f 0000004f: <GetById>: <Reg8: 6, Reg8: 0, UInt8: 4, string_id: 52481>  # String: 'firebaseJson' (Identifier)
0055 00000055: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 5, string_id: 49420>  # String: 'app_check_token_auto_refresh' (Identifier)
005b 0000005b: <PutById>: <Reg8: 2, Reg8: 6, UInt8: 1, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
0061 00000061: <LoadFromEnvironment>: <Reg8: 7, Reg8: 1, UInt8: 0>
0065 00000065: <LoadFromEnvironment>: <Reg8: 6, Reg8: 1, UInt8: 2>
0069 00000069: <GetByVal>: <Reg8: 6, Reg8: 6, Reg8: 5>
006d 0000006d: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
0072 00000072: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 2, string_id: 51429>  # String: 'isBoolean' (Identifier)
0078 00000078: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 3, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
007e 0000007e: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
0083 00000083: <JmpTrue>: <Addr8: 21, Reg8: 6>  # Address: 00000098
0086 00000086: <GetById>: <Reg8: 6, Reg8: 0, UInt8: 4, string_id: 52481>  # String: 'firebaseJson' (Identifier)
008c 0000008c: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 6, string_id: 51479>  # String: 'app_data_collection_default_enabled' (Identifier)
0092 00000092: <PutById>: <Reg8: 2, Reg8: 6, UInt8: 1, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
0098 00000098: <LoadFromEnvironment>: <Reg8: 7, Reg8: 1, UInt8: 0>
009c 0000009c: <LoadFromEnvironment>: <Reg8: 6, Reg8: 1, UInt8: 2>
00a0 000000a0: <GetByVal>: <Reg8: 6, Reg8: 6, Reg8: 5>
00a4 000000a4: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
00a9 000000a9: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 2, string_id: 51429>  # String: 'isBoolean' (Identifier)
00af 000000af: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 3, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
00b5 000000b5: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
00ba 000000ba: <JmpTrue>: <Addr8: 11, Reg8: 6>  # Address: 000000c5
00bd 000000bd: <LoadConstTrue>: <Reg8: 6>
00bf 000000bf: <PutById>: <Reg8: 2, Reg8: 6, UInt8: 1, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
00c5 000000c5: <GetByIdShort>: <Reg8: 8, Reg8: 0, UInt8: 7, string_id: 194>  # String: 'native' (Identifier)
00ca 000000ca: <GetById>: <Reg8: 7, Reg8: 8, UInt8: 8, string_id: 48173>  # String: 'setTokenAutoRefreshEnabled' (Identifier)
00d0 000000d0: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 3, string_id: 53530>  # String: 'isTokenAutoRefreshEnabled' (Identifier)
00d6 000000d6: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 8, Reg8: 6>
00db 000000db: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
00e1 000000e1: <JStrictEqualLong>: <Addr32: 182, Reg8: 6, Reg8: 4>  # Address: 00000197
00e8 000000e8: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
00ee 000000ee: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 10, string_id: 54100>  # String: 'providerOptions' (Identifier)
00f4 000000f4: <JStrictEqualLong>: <Addr32: 163, Reg8: 6, Reg8: 4>  # Address: 00000197
00fb 000000fb: <LoadFromEnvironment>: <Reg8: 7, Reg8: 1, UInt8: 0>
00ff 000000ff: <LoadFromEnvironment>: <Reg8: 6, Reg8: 1, UInt8: 2>
0103 00000103: <GetByVal>: <Reg8: 6, Reg8: 6, Reg8: 5>
0107 00000107: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
010c 0000010c: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 11, string_id: 52638>  # String: 'isString' (Identifier)
0112 00000112: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
0118 00000118: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 10, string_id: 54100>  # String: 'providerOptions' (Identifier)
011e 0000011e: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 12, string_id: 34784>  # String: 'android' (Identifier)
0124 00000124: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
012a 0000012a: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 4, Reg8: 6>
012f 0000012f: <JmpTrue>: <Addr8: 37, Reg8: 6>  # Address: 00000154
0132 00000132: <GetGlobalObject>: <Reg8: 6>
0134 00000134: <TryGetById>: <Reg8: 8, Reg8: 6, UInt8: 13, string_id: 18>  # String: 'Error' (Identifier)
013a 0000013a: <GetByIdShort>: <Reg8: 6, Reg8: 8, UInt8: 14, string_id: 165>  # String: 'prototype' (Identifier)
013f 0000013f: <CreateThis>: <Reg8: 7, Reg8: 6, Reg8: 8>
0143 00000143: <LoadConstString>: <Reg8: 11, string_id: 17167>  # String: 'Invalid configuration: no android provider configured while on android platform.' (String)
0147 00000147: <Mov>: <Reg8: 12, Reg8: 7>
014a 0000014a: <Construct>: <Reg8: 6, Reg8: 8, UInt8: 2>
014e 0000014e: <SelectObject>: <Reg8: 6, Reg8: 7, Reg8: 6>
0152 00000152: <Throw>: <Reg8: 6>
0154 00000154: <GetByIdShort>: <Reg8: 9, Reg8: 0, UInt8: 7, string_id: 194>  # String: 'native' (Identifier)
0159 00000159: <GetById>: <Reg8: 8, Reg8: 9, UInt8: 15, string_id: 39394>  # String: 'configureProvider' (Identifier)
015f 0000015f: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
0165 00000165: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 10, string_id: 54100>  # String: 'providerOptions' (Identifier)
016b 0000016b: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 12, string_id: 34784>  # String: 'android' (Identifier)
0171 00000171: <GetById>: <Reg8: 7, Reg8: 6, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
0177 00000177: <GetById>: <Reg8: 6, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
017d 0000017d: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 10, string_id: 54100>  # String: 'providerOptions' (Identifier)
0183 00000183: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 12, string_id: 34784>  # String: 'android' (Identifier)
0189 00000189: <GetById>: <Reg8: 6, Reg8: 6, UInt8: 16, string_id: 44760>  # String: 'debugToken' (Identifier)
018f 0000018f: <Call3>: <Reg8: 6, Reg8: 8, Reg8: 9, Reg8: 7, Reg8: 6>
0195 00000195: <Ret>: <Reg8: 6>
0197 00000197: <GetGlobalObject>: <Reg8: 6>
0199 00000199: <TryGetById>: <Reg8: 8, Reg8: 6, UInt8: 13, string_id: 18>  # String: 'Error' (Identifier)
019f 0000019f: <GetByIdShort>: <Reg8: 6, Reg8: 8, UInt8: 14, string_id: 165>  # String: 'prototype' (Identifier)
01a4 000001a4: <CreateThis>: <Reg8: 7, Reg8: 6, Reg8: 8>
01a8 000001a8: <LoadConstString>: <Reg8: 11, string_id: 17174>  # String: 'Invalid configuration: no provider or no provider options defined.' (String)
01ac 000001ac: <Mov>: <Reg8: 12, Reg8: 7>
01af 000001af: <Construct>: <Reg8: 6, Reg8: 8, UInt8: 2>
01b3 000001b3: <SelectObject>: <Reg8: 6, Reg8: 7, Reg8: 6>
01b7 000001b7: <Throw>: <Reg8: 6>
01b9 000001b9: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 17, string_id: 49016>  # String: 'isObject' (Identifier)
01bf 000001bf: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 2>
01c4 000001c4: <JmpTrue>: <Addr8: 37, Reg8: 3>  # Address: 000001e9
01c7 000001c7: <GetGlobalObject>: <Reg8: 3>
01c9 000001c9: <TryGetById>: <Reg8: 7, Reg8: 3, UInt8: 13, string_id: 18>  # String: 'Error' (Identifier)
01cf 000001cf: <GetByIdShort>: <Reg8: 3, Reg8: 7, UInt8: 14, string_id: 165>  # String: 'prototype' (Identifier)
01d4 000001d4: <CreateThis>: <Reg8: 6, Reg8: 3, Reg8: 7>
01d8 000001d8: <LoadConstString>: <Reg8: 11, string_id: 17171>  # String: 'Invalid configuration: no options defined.' (String)
01dc 000001dc: <Mov>: <Reg8: 12, Reg8: 6>
01df 000001df: <Construct>: <Reg8: 3, Reg8: 7, UInt8: 2>
01e3 000001e3: <SelectObject>: <Reg8: 3, Reg8: 6, Reg8: 3>
01e7 000001e7: <Throw>: <Reg8: 3>
01e9 000001e9: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
01ed 000001ed: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
01f1 000001f1: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 5>
01f5 000001f5: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
01fa 000001fa: <GetById>: <Reg8: 3, Reg8: 1, UInt8: 18, string_id: 53538>  # String: 'isUndefined' (Identifier)
0200 00000200: <GetById>: <Reg8: 1, Reg8: 2, UInt8: 9, string_id: 35831>  # String: 'provider' (Identifier)
0206 00000206: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
020b 0000020b: <JmpTrue>: <Addr8: 21, Reg8: 1>  # Address: 00000220
020e 0000020e: <GetByIdShort>: <Reg8: 1, Reg8: 0, UInt8: 7, string_id: 194>  # String: 'native' (Identifier)
0213 00000213: <GetById>: <Reg8: 0, Reg8: 1, UInt8: 19, string_id: 37764>  # String: 'initializeAppCheck' (Identifier)
0219 00000219: <Call2>: <Reg8: 0, Reg8: 0, Reg8: 1, Reg8: 2>
021e 0000021e: <Ret>: <Reg8: 0>
0220 00000220: <GetGlobalObject>: <Reg8: 0>
0222 00000222: <TryGetById>: <Reg8: 2, Reg8: 0, UInt8: 13, string_id: 18>  # String: 'Error' (Identifier)
0228 00000228: <GetByIdShort>: <Reg8: 0, Reg8: 2, UInt8: 14, string_id: 165>  # String: 'prototype' (Identifier)
022d 0000022d: <CreateThis>: <Reg8: 1, Reg8: 0, Reg8: 2>
0231 00000231: <LoadConstString>: <Reg8: 11, string_id: 17172>  # String: 'Invalid configuration: no provider defined.' (String)
0235 00000235: <Mov>: <Reg8: 12, Reg8: 1>
0238 00000238: <Construct>: <Reg8: 0, Reg8: 2, UInt8: 2>
023c 0000023c: <SelectObject>: <Reg8: 0, Reg8: 1, Reg8: 0>
0240 00000240: <Throw>: <Reg8: 0>
```

### Function 13701 — retained listing (appcheckinspect.out)

```text
13701 0x368f16 31 ReactNativeFirebaseAppCheckProvider
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 1>
0003 00000003: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 0>
0007 00000007: <GetByIdShort>: <Reg8: 3, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000c 0000000c: <GetEnvironment>: <Reg8: 0, UInt8: 0>
000f 0000000f: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 0>
0013 00000013: <LoadConstUndefined>: <Reg8: 0>
0015 00000015: <LoadThisNS>: <Reg8: 1>
0017 00000017: <Call3>: <Reg8: 1, Reg8: 3, Reg8: 0, Reg8: 1, Reg8: 2>
001d 0000001d: <Ret>: <Reg8: 0>
```

### Function 13707 — retained listing (appcheckinspect.out)

```text
13707 0x4ebacf 52 _initializeAppCheck
0000 00000000: <LoadConstUndefined>: <Reg8: 4>
0002 00000002: <LoadConstUndefined>: <Reg8: 0>
0004 00000004: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0007 00000007: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 2>
000b 0000000b: <GetByIdShort>: <Reg8: 3, Reg8: 2, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0010 00000010: <CreateEnvironment>: <Reg8: 2>
0012 00000012: <CreateGeneratorClosure>: <Reg8: 2, Reg8: 2, function_id: 13708>  # Function: [#13708  of 9 bytes]: 3 params @ offset 0x004ebb03
0017 00000017: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 2>
001c 0000001c: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
0020 00000020: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 2, string_id: 78>  # String: 'apply' (Identifier)
0025 00000025: <ReifyArguments>: <Reg8: 0>
0027 00000027: <Mov>: <Reg8: 1, Reg8: 0>
002a 0000002a: <LoadThisNS>: <Reg8: 0>
002c 0000002c: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
0032 00000032: <Ret>: <Reg8: 0>
```

### Function 13744 — retained listing (blinklast.out)

```text
13744 0x4ecc59 121 refresh
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 8>
0009 00000009: <JmpTrue>: <Addr8: 17, Reg8: 2>  # Address: 0000001a
000c 0000000c: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 9>
0010 00000010: <LoadConstUndefined>: <Reg8: 2>
0012 00000012: <Call1>: <Reg8: 2, Reg8: 3, Reg8: 2>
0016 00000016: <StoreToEnvironment>: <Reg8: 1, UInt8: 8, Reg8: 2>
001a 0000001a: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 10>
001e 0000001e: <JmpTrue>: <Addr8: 56, Reg8: 2>  # Address: 00000056
0021 00000021: <LoadConstTrue>: <Reg8: 2>
0023 00000023: <StoreNPToEnvironment>: <Reg8: 1, UInt8: 10, Reg8: 2>
0027 00000027: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 8>
002b 0000002b: <GetById>: <Reg8: 1, Reg8: 2, UInt8: 1, string_id: 50758>  # String: '_fetchCurrentState' (Identifier)
0031 00000031: <Call1>: <Reg8: 3, Reg8: 1, Reg8: 2>
0035 00000035: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 2, string_id: 238>  # String: 'then' (Identifier)
003a 0000003a: <CreateClosure>: <Reg8: 1, Reg8: 0, function_id: 13746>  # Function: [#13746  of 41 bytes]: 2 params @ offset 0x004eccea
003f 0000003f: <Call2>: <Reg8: 3, Reg8: 2, Reg8: 3, Reg8: 1>
0044 00000044: <GetById>: <Reg8: 2, Reg8: 3, UInt8: 3, string_id: 33310>  # String: 'finally' (Identifier)
004a 0000004a: <CreateClosure>: <Reg8: 1, Reg8: 0, function_id: 13748>  # Function: [#13748  of 13 bytes]: 1 params @ offset 0x004ecd13
004f 0000004f: <Call2>: <Reg8: 1, Reg8: 2, Reg8: 3, Reg8: 1>
0054 00000054: <Ret>: <Reg8: 1>
0056 00000056: <GetGlobalObject>: <Reg8: 1>
0058 00000058: <TryGetById>: <Reg8: 2, Reg8: 1, UInt8: 4, string_id: 33>  # String: 'Promise' (Identifier)
005e 0000005e: <GetByIdShort>: <Reg8: 1, Reg8: 2, UInt8: 5, string_id: 165>  # String: 'prototype' (Identifier)
0063 00000063: <CreateThis>: <Reg8: 1, Reg8: 1, Reg8: 2>
0067 00000067: <CreateClosure>: <Reg8: 4, Reg8: 0, function_id: 13745>  # Function: [#13745  of 24 bytes]: 2 params @ offset 0x004eccd2
006c 0000006c: <Mov>: <Reg8: 5, Reg8: 1>
006f 0000006f: <Construct>: <Reg8: 0, Reg8: 2, UInt8: 2>
0073 00000073: <SelectObject>: <Reg8: 0, Reg8: 1, Reg8: 0>
0077 00000077: <Ret>: <Reg8: 0>
```

### Function 19098 — retained listing (blinkauth.out)

```text
19098 0x5bb1a1 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 19099>  # Function: [#19099  of 9 bytes]: 1 params @ offset 0x005bb1c6
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 19101>  # Function: [#19101 handleLogin of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 19101 — retained listing (blinkauth.out)

```text
19101 0x3f26dd 29 handleLogin
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 19102 — retained listing (blinkmore.out)

```text
19102 0x5bb5af 64 handleChargeAsGuest
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 1>
0007 00000007: <LoadConstNull>: <Reg8: 1>
0009 00000009: <JEqual>: <Addr8: 14, Reg8: 2, Reg8: 1>  # Address: 00000017
000d 0000000d: <LoadFromEnvironment>: <Reg8: 2, Reg8: 0, UInt8: 1>
0011 00000011: <LoadConstUndefined>: <Reg8: 1>
0013 00000013: <Call1>: <Reg8: 1, Reg8: 2, Reg8: 1>
0017 00000017: <LoadFromEnvironment>: <Reg8: 3, Reg8: 0, UInt8: 0>
001b 0000001b: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 196>  # String: 'navigate' (Identifier)
0020 00000020: <NewObject>: <Reg8: 1>
0022 00000022: <LoadConstTrue>: <Reg8: 4>
0024 00000024: <PutNewOwnById>: <Reg8: 1, Reg8: 4, string_id: 40865>  # String: 'guestEnable' (Identifier)
0029 00000029: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 2>
002d 0000002d: <PutNewOwnById>: <Reg8: 1, Reg8: 0, string_id: 41841>  # String: 'returnToPreviousScreen' (Identifier)
0032 00000032: <LoadConstString>: <Reg8: 0, string_id: 16170>  # String: 'SignUpGuestScreen' (String)
0036 00000036: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
003c 0000003c: <LoadConstUndefined>: <Reg8: 0>
003e 0000003e: <Ret>: <Reg8: 0>
```

### Function 19103 — retained listing (blinkmore.out)

```text
19103 0x5bb5ef 441 
0000 00000000: <LoadParam>: <Reg8: 4, UInt8: 2>
0003 00000003: <LoadParam>: <Reg8: 2, UInt8: 6>
0006 00000006: <LoadParam>: <Reg8: 5, UInt8: 7>
0009 00000009: <CreateEnvironment>: <Reg8: 1>
000b 0000000b: <LoadConstZero>: <Reg8: 0>
000d 0000000d: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 0>
0011 00000011: <LoadConstUndefined>: <Reg8: 0>
0013 00000013: <Call2>: <Reg8: 6, Reg8: 4, Reg8: 0, Reg8: 3>
0018 00000018: <GetGlobalObject>: <Reg8: 17>
001a 0000001a: <TryGetById>: <Reg8: 9, Reg8: 17, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0020 00000020: <GetByIdShort>: <Reg8: 8, Reg8: 9, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0025 00000025: <NewObject>: <Reg8: 7>
0027 00000027: <LoadConstTrue>: <Reg8: 3>
0029 00000029: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 3, string_id: 252>  # String: 'value' (Identifier)
002d 0000002d: <LoadConstString>: <Reg8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0031 00000031: <Call4>: <Reg8: 3, Reg8: 8, Reg8: 9, Reg8: 2, Reg8: 3, Reg8: 7>
0038 00000038: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
003e 0000003e: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
0041 00000041: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0045 00000045: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
004a 0000004a: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
004f 0000004f: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
0052 00000052: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0056 00000056: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
005b 0000005b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 3>
005f 0000005f: <LoadConstUInt8>: <Reg8: 3, UInt8: 3>
0062 00000062: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0066 00000066: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
006b 0000006b: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0070 00000070: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 3>
0074 00000074: <LoadConstUInt8>: <Reg8: 3, UInt8: 4>
0077 00000077: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
007b 0000007b: <Call2>: <Reg8: 8, Reg8: 4, Reg8: 0, Reg8: 3>
0080 00000080: <JmpFalse>: <Addr8: 17, Reg8: 8>  # Address: 00000091
0083 00000083: <GetByIdShort>: <Reg8: 6, Reg8: 8, UInt8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0088 00000088: <Mov>: <Reg8: 3, Reg8: 8>
008b 0000008b: <JmpTrueLong>: <Addr32: 269, Reg8: 6>  # Address: 00000198
0091 00000091: <TryGetById>: <Reg8: 6, Reg8: 17, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0097 00000097: <GetByIdShort>: <Reg8: 16, Reg8: 6, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
009c 0000009c: <LoadConstNull>: <Reg8: 6>
009e 0000009e: <NewObjectWithParent>: <Reg8: 15, Reg8: 6>
00a1 000000a1: <PutNewOwnByIdShort>: <Reg8: 15, Reg8: 8, string_id: 122>  # String: 'default' (Identifier)
00a5 000000a5: <TryGetById>: <Reg8: 6, Reg8: 17, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
00ab 000000ab: <Call2>: <Reg8: 6, Reg8: 6, Reg8: 0, Reg8: 8>
00b0 000000b0: <Mov>: <Reg8: 3, Reg8: 15>
00b3 000000b3: <JStrictNotEqualLong>: <Addr32: 229, Reg8: 6, Reg8: 8>  # Address: 00000198
00ba 000000ba: <LoadConstUndefined>: <Reg8: 6>
00bc 000000bc: <JmpTrue>: <Addr8: 19, Reg8: 0>  # Address: 000000cf
00bf 000000bf: <GetByIdShort>: <Reg8: 7, Reg8: 17, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
00c4 000000c4: <LoadConstString>: <Reg8: 9, string_id: 33403>  # String: 'function' (Identifier)
00c8 000000c8: <TypeOf>: <Reg8: 7, Reg8: 7>
00cb 000000cb: <StrictNeq>: <Reg8: 6, Reg8: 9, Reg8: 7>
00cf 000000cf: <LoadConstUndefined>: <Reg8: 7>
00d1 000000d1: <JmpTrue>: <Addr8: 29, Reg8: 6>  # Address: 000000ee
00d4 000000d4: <TryGetById>: <Reg8: 6, Reg8: 17, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
00da 000000da: <GetByIdShort>: <Reg8: 9, Reg8: 6, UInt8: 5, string_id: 165>  # String: 'prototype' (Identifier)
00df 000000df: <CreateThis>: <Reg8: 9, Reg8: 9, Reg8: 6>
00e3 000000e3: <Mov>: <Reg8: 25, Reg8: 9>
00e6 000000e6: <Construct>: <Reg8: 6, Reg8: 6, UInt8: 1>
00ea 000000ea: <SelectObject>: <Reg8: 7, Reg8: 9, Reg8: 6>
00ee 000000ee: <JmpFalse>: <Addr8: 30, Reg8: 7>  # Address: 0000010c
00f1 000000f1: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 6, string_id: 147>  # String: 'has' (Identifier)
00f6 000000f6: <Call2>: <Reg8: 6, Reg8: 6, Reg8: 7, Reg8: 8>
00fb 000000fb: <JmpTrueLong>: <Addr32: 147, Reg8: 6>  # Address: 0000018e
0101 00000101: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
0106 00000106: <Call3>: <Reg8: 6, Reg8: 6, Reg8: 7, Reg8: 8, Reg8: 15>
010c 0000010c: <Mov>: <Reg8: 13, Reg8: 8>
010f 0000010f: <LoadConstString>: <Reg8: 9, string_id: 122>  # String: 'default' (Identifier)
0113 00000113: <LoadConstUndefined>: <Reg8: 6>
0115 00000115: <Mov>: <Reg8: 3, Reg8: 15>
0118 00000118: <GetPNameList>: <Reg8: 14, Reg8: 13, Reg8: 12, Reg8: 11>
011d 0000011d: <JmpUndefined>: <Addr8: 123, Reg8: 14>  # Address: 00000198
0120 00000120: <Mov>: <Reg8: 3, Reg8: 15>
0123 00000123: <GetNextPName>: <Reg8: 10, Reg8: 14, Reg8: 13, Reg8: 12, Reg8: 11>
0129 00000129: <JmpUndefined>: <Addr8: 111, Reg8: 10>  # Address: 00000198
012c 0000012c: <Mov>: <Reg8: 19, Reg8: 10>
012f 0000012f: <StrictNeq>: <Reg8: 18, Reg8: 9, Reg8: 19>
0133 00000133: <JmpFalse>: <Addr8: 21, Reg8: 18>  # Address: 00000148
0136 00000136: <NewObject>: <Reg8: 20>
0138 00000138: <GetByIdShort>: <Reg8: 21, Reg8: 20, UInt8: 8, string_id: 148>  # String: 'hasOwnProperty' (Identifier)
013d 0000013d: <GetByIdShort>: <Reg8: 20, Reg8: 21, UInt8: 9, string_id: 91>  # String: 'call' (Identifier)
0142 00000142: <Call3>: <Reg8: 18, Reg8: 20, Reg8: 21, Reg8: 8, Reg8: 19>
0148 00000148: <JmpFalse>: <Addr8: -40, Reg8: 18>  # Address: 00000120
014b 0000014b: <Mov>: <Reg8: 18, Reg8: 16>
014e 0000014e: <JmpFalse>: <Addr8: 20, Reg8: 18>  # Address: 00000162
0151 00000151: <TryGetById>: <Reg8: 21, Reg8: 17, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0157 00000157: <GetByIdShort>: <Reg8: 20, Reg8: 21, UInt8: 10, string_id: 145>  # String: 'getOwnPropertyDescriptor' (Identifier)
015c 0000015c: <Call3>: <Reg8: 18, Reg8: 20, Reg8: 21, Reg8: 8, Reg8: 19>
0162 00000162: <JmpFalse>: <Addr8: 19, Reg8: 18>  # Address: 00000175
0165 00000165: <GetByIdShort>: <Reg8: 20, Reg8: 18, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
016a 0000016a: <JmpTrue>: <Addr8: 24, Reg8: 20>  # Address: 00000182
016d 0000016d: <GetByIdShort>: <Reg8: 20, Reg8: 18, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
0172 00000172: <JmpTrue>: <Addr8: 16, Reg8: 20>  # Address: 00000182
0175 00000175: <GetByVal>: <Reg8: 20, Reg8: 8, Reg8: 19>
0179 00000179: <PutByVal>: <Reg8: 15, Reg8: 19, Reg8: 20>
017d 0000017d: <Mov>: <Reg8: 6, Reg8: 18>
0180 00000180: <Jmp>: <Addr8: -96>  # Address: 00000120
0182 00000182: <Call4>: <Reg8: 19, Reg8: 16, Reg8: 0, Reg8: 15, Reg8: 19, Reg8: 18>
0189 00000189: <Mov>: <Reg8: 6, Reg8: 18>
018c 0000018c: <Jmp>: <Addr8: -108>  # Address: 00000120
018e 0000018e: <GetByIdShort>: <Reg8: 6, Reg8: 7, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
0193 00000193: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 7, Reg8: 8>
0198 00000198: <StoreToEnvironment>: <Reg8: 1, UInt8: 2, Reg8: 3>
019c 0000019c: <LoadConstUInt8>: <Reg8: 3, UInt8: 5>
019f 0000019f: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
01a3 000001a3: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
01a8 000001a8: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
01ac 000001ac: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 19104>  # Function: [#19104 Loading of 143 bytes]: 2 params @ offset 0x005bb7a8
01b1 000001b1: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
01b7 000001b7: <Ret>: <Reg8: 0>
```

### Function 19104 — retained listing (blinkmore.out)

```text
19104 0x5bb7a8 143 Loading
0000 00000000: <LoadParam>: <Reg8: 6, UInt8: 1>
0003 00000003: <GetEnvironment>: <Reg8: 7, UInt8: 0>
0006 00000006: <LoadFromEnvironment>: <Reg8: 0, Reg8: 7, UInt8: 3>
000a 0000000a: <GetByIdShort>: <Reg8: 3, Reg8: 0, UInt8: 1, string_id: 168>  # String: 'jsx' (Identifier)
000f 0000000f: <LoadFromEnvironment>: <Reg8: 0, Reg8: 7, UInt8: 0>
0013 00000013: <GetByIdShort>: <Reg8: 2, Reg8: 0, UInt8: 2, string_id: 30>  # String: 'View' (Identifier)
0018 00000018: <NewObjectWithBuffer>: <Reg8: 1, UInt16: 4, UInt16: 2, UInt16: 30671, UInt16: 47687>  # Object: {'accessible': false, 'accessibilityLabel': 'Loading View'}
0022 00000022: <LoadConstNull>: <Reg8: 4>
0024 00000024: <Eq>: <Reg8: 8, Reg8: 6, Reg8: 4>
0028 00000028: <LoadConstUndefined>: <Reg8: 0>
002a 0000002a: <LoadConstUndefined>: <Reg8: 5>
002c 0000002c: <JmpTrue>: <Addr8: 8, Reg8: 8>  # Address: 00000034
002f 0000002f: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 3, string_id: 116>  # String: 'style' (Identifier)
0034 00000034: <JNotEqual>: <Addr8: 18, Reg8: 5, Reg8: 4>  # Address: 00000046
0038 00000038: <LoadFromEnvironment>: <Reg8: 4, Reg8: 7, UInt8: 1>
003c 0000003c: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0041 00000041: <GetByIdShort>: <Reg8: 5, Reg8: 4, UInt8: 5, string_id: 117>  # String: 'container' (Identifier)
0046 00000046: <NewArray>: <Reg8: 4, UInt16: 1>
004a 0000004a: <PutOwnByIndex>: <Reg8: 4, Reg8: 5, UInt8: 0>
004e 0000004e: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 4, string_id: 116>  # String: 'style' (Identifier)
0052 00000052: <LoadFromEnvironment>: <Reg8: 4, Reg8: 7, UInt8: 3>
0056 00000056: <GetByIdShort>: <Reg8: 6, Reg8: 4, UInt8: 1, string_id: 168>  # String: 'jsx' (Identifier)
005b 0000005b: <LoadFromEnvironment>: <Reg8: 4, Reg8: 7, UInt8: 0>
005f 0000005f: <GetById>: <Reg8: 5, Reg8: 4, UInt8: 6, string_id: 36968>  # String: 'ActivityIndicator' (Identifier)
0065 00000065: <NewObjectWithBuffer>: <Reg8: 4, UInt16: 3, UInt16: 2, UInt16: 31291, UInt16: 51578>  # Object: {'accessibilityLabel': 'Loading Loader', 'size': 'large'}
006f 0000006f: <LoadFromEnvironment>: <Reg8: 7, Reg8: 7, UInt8: 2>
0073 00000073: <GetById>: <Reg8: 7, Reg8: 7, UInt8: 7, string_id: 50129>  # String: 'LIGHT_GREEN' (Identifier)
0079 00000079: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 101>  # String: 'color' (Identifier)
007d 0000007d: <Call3>: <Reg8: 4, Reg8: 6, Reg8: 0, Reg8: 5, Reg8: 4>
0083 00000083: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
0087 00000087: <Call3>: <Reg8: 0, Reg8: 3, Reg8: 0, Reg8: 2, Reg8: 1>
008d 0000008d: <Ret>: <Reg8: 0>
```

### Function 19105 — retained listing (blinkmore.out)

```text
19105 0x5bb837 99 
0000 00000000: <LoadParam>: <Reg8: 2, UInt8: 6>
0003 00000003: <GetGlobalObject>: <Reg8: 0>
0005 00000005: <TryGetById>: <Reg8: 4, Reg8: 0, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
000b 0000000b: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0010 00000010: <NewObject>: <Reg8: 1>
0012 00000012: <LoadConstTrue>: <Reg8: 0>
0014 00000014: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 0, string_id: 252>  # String: 'value' (Identifier)
0018 00000018: <LoadConstString>: <Reg8: 0, string_id: 60>  # String: '__esModule' (Identifier)
001c 0000001c: <Call4>: <Reg8: 0, Reg8: 3, Reg8: 4, Reg8: 2, Reg8: 0, Reg8: 1>
0023 00000023: <LoadConstUndefined>: <Reg8: 0>
0025 00000025: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
002b 0000002b: <LoadParam>: <Reg8: 3, UInt8: 7>
002e 0000002e: <LoadConstZero>: <Reg8: 1>
0030 00000030: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 1>
0034 00000034: <LoadParam>: <Reg8: 1, UInt8: 2>
0037 00000037: <Call2>: <Reg8: 1, Reg8: 1, Reg8: 0, Reg8: 3>
003c 0000003c: <GetByIdShort>: <Reg8: 4, Reg8: 1, UInt8: 3, string_id: 41>  # String: 'StyleSheet' (Identifier)
0041 00000041: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 4, string_id: 118>  # String: 'create' (Identifier)
0046 00000046: <NewObject>: <Reg8: 1>
0048 00000048: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 6, UInt16: 6, UInt16: 31294, UInt16: 59227>  # Object: {'justifyContent': 'center', 'alignItems': 'center', 'height': '100%', 'marginTop': 4294967266, 'marginLeft': 4294967278, 'zIndex': 1}
0052 00000052: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 5, string_id: 117>  # String: 'container' (Identifier)
0056 00000056: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
005b 0000005b: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0061 00000061: <Ret>: <Reg8: 0>
```

### Function 19106 — retained listing (blinkmore.out)

```text
19106 0x5bb89a 157 
0000 00000000: <CreateEnvironment>: <Reg8: 1>
0002 00000002: <LoadParam>: <Reg8: 4, UInt8: 2>
0005 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
0008 00000008: <LoadParam>: <Reg8: 5, UInt8: 7>
000b 0000000b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 4>
000f 0000000f: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 5>
0013 00000013: <LoadConstZero>: <Reg8: 0>
0015 00000015: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 0>
0019 00000019: <LoadConstUndefined>: <Reg8: 0>
001b 0000001b: <Call2>: <Reg8: 6, Reg8: 4, Reg8: 0, Reg8: 3>
0020 00000020: <GetGlobalObject>: <Reg8: 3>
0022 00000022: <TryGetById>: <Reg8: 9, Reg8: 3, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0028 00000028: <GetByIdShort>: <Reg8: 8, Reg8: 9, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
002d 0000002d: <NewObject>: <Reg8: 7>
002f 0000002f: <LoadConstTrue>: <Reg8: 3>
0031 00000031: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 3, string_id: 252>  # String: 'value' (Identifier)
0035 00000035: <LoadConstString>: <Reg8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0039 00000039: <Call4>: <Reg8: 3, Reg8: 8, Reg8: 9, Reg8: 2, Reg8: 3, Reg8: 7>
0040 00000040: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0046 00000046: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
0049 00000049: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
004d 0000004d: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0052 00000052: <StoreToEnvironment>: <Reg8: 1, UInt8: 2, Reg8: 3>
0056 00000056: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
0059 00000059: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
005d 0000005d: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0062 00000062: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0067 00000067: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
006b 0000006b: <LoadConstUInt8>: <Reg8: 3, UInt8: 3>
006e 0000006e: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0072 00000072: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0077 00000077: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
007c 0000007c: <StoreToEnvironment>: <Reg8: 1, UInt8: 4, Reg8: 3>
0080 00000080: <LoadConstUInt8>: <Reg8: 3, UInt8: 4>
0083 00000083: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0087 00000087: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
008c 0000008c: <StoreToEnvironment>: <Reg8: 1, UInt8: 5, Reg8: 3>
0090 00000090: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 19107>  # Function: [#19107 RoundButton of 356 bytes]: 2 params @ offset 0x005bb937
0095 00000095: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
009b 0000009b: <Ret>: <Reg8: 0>
```

### Function 19107 — retained listing (blinkmore.out)

```text
19107 0x5bb937 356 RoundButton
0000 00000000: <LoadParam>: <Reg8: 0, UInt8: 1>
0003 00000003: <GetByIdShort>: <Reg8: 4, Reg8: 0, UInt8: 1, string_id: 202>  # String: 'onPress' (Identifier)
0008 00000008: <GetByIdShort>: <Reg8: 7, Reg8: 0, UInt8: 2, string_id: 62>  # String: 'asset' (Identifier)
000d 0000000d: <LoadConstUndefined>: <Reg8: 3>
000f 0000000f: <JStrictNotEqual>: <Addr8: 22, Reg8: 7, Reg8: 3>  # Address: 00000025
0013 00000013: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0016 00000016: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 3>
001a 0000001a: <GetByIdShort>: <Reg8: 1, Reg8: 1, UInt8: 3, string_id: 122>  # String: 'default' (Identifier)
001f 0000001f: <GetById>: <Reg8: 7, Reg8: 1, UInt8: 4, string_id: 49651>  # String: 'CLOSE_ICON' (Identifier)
0025 00000025: <GetByIdShort>: <Reg8: 1, Reg8: 0, UInt8: 5, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
002a 0000002a: <LoadConstString>: <Reg8: 11, string_id: 3620>  # String: 'Close' (String)
002e 0000002e: <JStrictEqual>: <Addr8: 7, Reg8: 1, Reg8: 3>  # Address: 00000035
0032 00000032: <Mov>: <Reg8: 11, Reg8: 1>
0035 00000035: <GetByIdShort>: <Reg8: 8, Reg8: 0, UInt8: 6, string_id: 116>  # String: 'style' (Identifier)
003a 0000003a: <GetById>: <Reg8: 1, Reg8: 0, UInt8: 7, string_id: 45357>  # String: 'activeOpacity' (Identifier)
0040 00000040: <LoadConstDouble>: <Reg8: 10, Double: 0.6>
004a 0000004a: <JStrictEqual>: <Addr8: 7, Reg8: 1, Reg8: 3>  # Address: 00000051
004e 0000004e: <Mov>: <Reg8: 10, Reg8: 1>
0051 00000051: <GetById>: <Reg8: 6, Reg8: 0, UInt8: 8, string_id: 38544>  # String: 'screenDismiss' (Identifier)
0057 00000057: <GetById>: <Reg8: 5, Reg8: 0, UInt8: 9, string_id: 38956>  # String: 'alignScreenEnd' (Identifier)
005d 0000005d: <GetEnvironment>: <Reg8: 9, UInt8: 0>
0060 00000060: <LoadFromEnvironment>: <Reg8: 0, Reg8: 9, UInt8: 5>
0064 00000064: <GetByIdShort>: <Reg8: 2, Reg8: 0, UInt8: 10, string_id: 168>  # String: 'jsx' (Identifier)
0069 00000069: <LoadFromEnvironment>: <Reg8: 0, Reg8: 9, UInt8: 2>
006d 0000006d: <GetByIdShort>: <Reg8: 1, Reg8: 0, UInt8: 11, string_id: 46>  # String: 'TouchableOpacity' (Identifier)
0072 00000072: <NewObject>: <Reg8: 0>
0074 00000074: <LoadConstFalse>: <Reg8: 12>
0076 00000076: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 12, string_id: 69>  # String: 'accessible' (Identifier)
007a 0000007a: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 11, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
007e 0000007e: <PutNewOwnById>: <Reg8: 0, Reg8: 10, string_id: 45357>  # String: 'activeOpacity' (Identifier)
0083 00000083: <NewObjectWithBuffer>: <Reg8: 10, UInt16: 4, UInt16: 4, UInt16: 30725, UInt16: 4833>  # Object: {'top': 20, 'bottom': 20, 'left': 20, 'right': 20}
008d 0000008d: <PutNewOwnById>: <Reg8: 0, Reg8: 10, string_id: 49398>  # String: 'hitSlop' (Identifier)
0092 00000092: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 202>  # String: 'onPress' (Identifier)
0096 00000096: <LoadFromEnvironment>: <Reg8: 4, Reg8: 9, UInt8: 4>
009a 0000009a: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 3, string_id: 122>  # String: 'default' (Identifier)
009f 0000009f: <GetById>: <Reg8: 10, Reg8: 4, UInt8: 12, string_id: 33441>  # String: 'button' (Identifier)
00a5 000000a5: <NewArray>: <Reg8: 4, UInt16: 4>
00a9 000000a9: <PutOwnByIndex>: <Reg8: 4, Reg8: 10, UInt8: 0>
00ad 000000ad: <PutOwnByIndex>: <Reg8: 4, Reg8: 8, UInt8: 1>
00b1 000000b1: <JmpFalse>: <Addr8: 18, Reg8: 6>  # Address: 000000c3
00b4 000000b4: <LoadFromEnvironment>: <Reg8: 8, Reg8: 9, UInt8: 4>
00b8 000000b8: <GetByIdShort>: <Reg8: 8, Reg8: 8, UInt8: 3, string_id: 122>  # String: 'default' (Identifier)
00bd 000000bd: <GetById>: <Reg8: 6, Reg8: 8, UInt8: 13, string_id: 38937>  # String: 'screenCloseButton' (Identifier)
00c3 000000c3: <PutOwnByIndex>: <Reg8: 4, Reg8: 6, UInt8: 2>
00c7 000000c7: <JmpFalse>: <Addr8: 18, Reg8: 5>  # Address: 000000d9
00ca 000000ca: <LoadFromEnvironment>: <Reg8: 6, Reg8: 9, UInt8: 4>
00ce 000000ce: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 3, string_id: 122>  # String: 'default' (Identifier)
00d3 000000d3: <GetById>: <Reg8: 5, Reg8: 6, UInt8: 14, string_id: 48861>  # String: 'alignEnd' (Identifier)
00d9 000000d9: <PutOwnByIndex>: <Reg8: 4, Reg8: 5, UInt8: 3>
00dd 000000dd: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 116>  # String: 'style' (Identifier)
00e1 000000e1: <LoadFromEnvironment>: <Reg8: 4, Reg8: 9, UInt8: 5>
00e5 000000e5: <GetByIdShort>: <Reg8: 6, Reg8: 4, UInt8: 10, string_id: 168>  # String: 'jsx' (Identifier)
00ea 000000ea: <LoadFromEnvironment>: <Reg8: 10, Reg8: 9, UInt8: 0>
00ee 000000ee: <LoadFromEnvironment>: <Reg8: 8, Reg8: 9, UInt8: 1>
00f2 000000f2: <LoadConstUInt8>: <Reg8: 4, UInt8: 5>
00f5 000000f5: <GetByVal>: <Reg8: 4, Reg8: 8, Reg8: 4>
00f9 000000f9: <Call2>: <Reg8: 4, Reg8: 10, Reg8: 3, Reg8: 4>
00fe 000000fe: <GetByIdShort>: <Reg8: 5, Reg8: 4, UInt8: 15, string_id: 55>  # String: 'WithLocalSvg' (Identifier)
0103 00000103: <NewObject>: <Reg8: 4>
0105 00000105: <LoadConstUInt8>: <Reg8: 11, UInt8: 6>
0108 00000108: <GetByVal>: <Reg8: 8, Reg8: 8, Reg8: 11>
010c 0000010c: <Call2>: <Reg8: 8, Reg8: 10, Reg8: 3, Reg8: 8>
0111 00000111: <GetByIdShort>: <Reg8: 8, Reg8: 8, UInt8: 16, string_id: 162>  # String: 'isTablet' (Identifier)
0116 00000116: <Call1>: <Reg8: 12, Reg8: 8, Reg8: 3>
011a 0000011a: <LoadConstUInt8>: <Reg8: 8, UInt8: 40>
011d 0000011d: <Mov>: <Reg8: 10, Reg8: 8>
0120 00000120: <JmpFalse>: <Addr8: 6, Reg8: 12>  # Address: 00000126
0123 00000123: <LoadConstUInt8>: <Reg8: 10, UInt8: 50>
0126 00000126: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 10, string_id: 115>  # String: 'height' (Identifier)
012a 0000012a: <LoadFromEnvironment>: <Reg8: 10, Reg8: 9, UInt8: 0>
012e 0000012e: <LoadFromEnvironment>: <Reg8: 9, Reg8: 9, UInt8: 1>
0132 00000132: <GetByVal>: <Reg8: 9, Reg8: 9, Reg8: 11>
0136 00000136: <Call2>: <Reg8: 9, Reg8: 10, Reg8: 3, Reg8: 9>
013b 0000013b: <GetByIdShort>: <Reg8: 9, Reg8: 9, UInt8: 16, string_id: 162>  # String: 'isTablet' (Identifier)
0140 00000140: <Call1>: <Reg8: 9, Reg8: 9, Reg8: 3>
0144 00000144: <JmpFalse>: <Addr8: 6, Reg8: 9>  # Address: 0000014a
0147 00000147: <LoadConstUInt8>: <Reg8: 8, UInt8: 50>
014a 0000014a: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 8, string_id: 112>  # String: 'width' (Identifier)
014e 0000014e: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 62>  # String: 'asset' (Identifier)
0152 00000152: <Call3>: <Reg8: 4, Reg8: 6, Reg8: 3, Reg8: 5, Reg8: 4>
0158 00000158: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
015c 0000015c: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
0162 00000162: <Ret>: <Reg8: 0>
```

### Function 19108 — retained listing (blinkmore.out)

```text
19108 0x5bba9b 433 
0000 00000000: <LoadParam>: <Reg8: 4, UInt8: 2>
0003 00000003: <LoadParam>: <Reg8: 2, UInt8: 6>
0006 00000006: <LoadParam>: <Reg8: 5, UInt8: 7>
0009 00000009: <GetGlobalObject>: <Reg8: 15>
000b 0000000b: <TryGetById>: <Reg8: 6, Reg8: 15, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0011 00000011: <GetByIdShort>: <Reg8: 3, Reg8: 6, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0016 00000016: <NewObject>: <Reg8: 1>
0018 00000018: <LoadConstTrue>: <Reg8: 0>
001a 0000001a: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 0, string_id: 252>  # String: 'value' (Identifier)
001e 0000001e: <LoadConstString>: <Reg8: 0, string_id: 60>  # String: '__esModule' (Identifier)
0022 00000022: <Call4>: <Reg8: 0, Reg8: 3, Reg8: 6, Reg8: 2, Reg8: 0, Reg8: 1>
0029 00000029: <LoadConstUndefined>: <Reg8: 0>
002b 0000002b: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0031 00000031: <LoadConstZero>: <Reg8: 1>
0033 00000033: <GetByVal>: <Reg8: 1, Reg8: 5, Reg8: 1>
0037 00000037: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1>
003c 0000003c: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
003f 0000003f: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0043 00000043: <Call2>: <Reg8: 5, Reg8: 4, Reg8: 0, Reg8: 3>
0048 00000048: <JmpFalse>: <Addr8: 17, Reg8: 5>  # Address: 00000059
004b 0000004b: <GetByIdShort>: <Reg8: 3, Reg8: 5, UInt8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0050 00000050: <Mov>: <Reg8: 6, Reg8: 5>
0053 00000053: <JmpTrueLong>: <Addr32: 269, Reg8: 3>  # Address: 00000160
0059 00000059: <TryGetById>: <Reg8: 3, Reg8: 15, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
005f 0000005f: <GetByIdShort>: <Reg8: 14, Reg8: 3, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0064 00000064: <LoadConstNull>: <Reg8: 3>
0066 00000066: <NewObjectWithParent>: <Reg8: 13, Reg8: 3>
0069 00000069: <PutNewOwnByIdShort>: <Reg8: 13, Reg8: 5, string_id: 122>  # String: 'default' (Identifier)
006d 0000006d: <TryGetById>: <Reg8: 3, Reg8: 15, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0073 00000073: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 0, Reg8: 5>
0078 00000078: <Mov>: <Reg8: 6, Reg8: 13>
007b 0000007b: <JStrictNotEqualLong>: <Addr32: 229, Reg8: 3, Reg8: 5>  # Address: 00000160
0082 00000082: <LoadConstUndefined>: <Reg8: 3>
0084 00000084: <JmpTrue>: <Addr8: 19, Reg8: 0>  # Address: 00000097
0087 00000087: <GetByIdShort>: <Reg8: 4, Reg8: 15, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
008c 0000008c: <LoadConstString>: <Reg8: 7, string_id: 33403>  # String: 'function' (Identifier)
0090 00000090: <TypeOf>: <Reg8: 4, Reg8: 4>
0093 00000093: <StrictNeq>: <Reg8: 3, Reg8: 7, Reg8: 4>
0097 00000097: <LoadConstUndefined>: <Reg8: 4>
0099 00000099: <JmpTrue>: <Addr8: 29, Reg8: 3>  # Address: 000000b6
009c 0000009c: <TryGetById>: <Reg8: 3, Reg8: 15, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
00a2 000000a2: <GetByIdShort>: <Reg8: 7, Reg8: 3, UInt8: 5, string_id: 165>  # String: 'prototype' (Identifier)
00a7 000000a7: <CreateThis>: <Reg8: 7, Reg8: 7, Reg8: 3>
00ab 000000ab: <Mov>: <Reg8: 23, Reg8: 7>
00ae 000000ae: <Construct>: <Reg8: 3, Reg8: 3, UInt8: 1>
00b2 000000b2: <SelectObject>: <Reg8: 4, Reg8: 7, Reg8: 3>
00b6 000000b6: <JmpFalse>: <Addr8: 30, Reg8: 4>  # Address: 000000d4
00b9 000000b9: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 6, string_id: 147>  # String: 'has' (Identifier)
00be 000000be: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 5>
00c3 000000c3: <JmpTrueLong>: <Addr32: 147, Reg8: 3>  # Address: 00000156
00c9 000000c9: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
00ce 000000ce: <Call3>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 5, Reg8: 13>
00d4 000000d4: <Mov>: <Reg8: 11, Reg8: 5>
00d7 000000d7: <LoadConstString>: <Reg8: 7, string_id: 122>  # String: 'default' (Identifier)
00db 000000db: <LoadConstUndefined>: <Reg8: 3>
00dd 000000dd: <Mov>: <Reg8: 6, Reg8: 13>
00e0 000000e0: <GetPNameList>: <Reg8: 12, Reg8: 11, Reg8: 10, Reg8: 9>
00e5 000000e5: <JmpUndefined>: <Addr8: 123, Reg8: 12>  # Address: 00000160
00e8 000000e8: <Mov>: <Reg8: 6, Reg8: 13>
00eb 000000eb: <GetNextPName>: <Reg8: 8, Reg8: 12, Reg8: 11, Reg8: 10, Reg8: 9>
00f1 000000f1: <JmpUndefined>: <Addr8: 111, Reg8: 8>  # Address: 00000160
00f4 000000f4: <Mov>: <Reg8: 17, Reg8: 8>
00f7 000000f7: <StrictNeq>: <Reg8: 16, Reg8: 7, Reg8: 17>
00fb 000000fb: <JmpFalse>: <Addr8: 21, Reg8: 16>  # Address: 00000110
00fe 000000fe: <NewObject>: <Reg8: 18>
0100 00000100: <GetByIdShort>: <Reg8: 19, Reg8: 18, UInt8: 8, string_id: 148>  # String: 'hasOwnProperty' (Identifier)
0105 00000105: <GetByIdShort>: <Reg8: 18, Reg8: 19, UInt8: 9, string_id: 91>  # String: 'call' (Identifier)
010a 0000010a: <Call3>: <Reg8: 16, Reg8: 18, Reg8: 19, Reg8: 5, Reg8: 17>
0110 00000110: <JmpFalse>: <Addr8: -40, Reg8: 16>  # Address: 000000e8
0113 00000113: <Mov>: <Reg8: 16, Reg8: 14>
0116 00000116: <JmpFalse>: <Addr8: 20, Reg8: 16>  # Address: 0000012a
0119 00000119: <TryGetById>: <Reg8: 19, Reg8: 15, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
011f 0000011f: <GetByIdShort>: <Reg8: 18, Reg8: 19, UInt8: 10, string_id: 145>  # String: 'getOwnPropertyDescriptor' (Identifier)
0124 00000124: <Call3>: <Reg8: 16, Reg8: 18, Reg8: 19, Reg8: 5, Reg8: 17>
012a 0000012a: <JmpFalse>: <Addr8: 19, Reg8: 16>  # Address: 0000013d
012d 0000012d: <GetByIdShort>: <Reg8: 18, Reg8: 16, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
0132 00000132: <JmpTrue>: <Addr8: 24, Reg8: 18>  # Address: 0000014a
0135 00000135: <GetByIdShort>: <Reg8: 18, Reg8: 16, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
013a 0000013a: <JmpTrue>: <Addr8: 16, Reg8: 18>  # Address: 0000014a
013d 0000013d: <GetByVal>: <Reg8: 18, Reg8: 5, Reg8: 17>
0141 00000141: <PutByVal>: <Reg8: 13, Reg8: 17, Reg8: 18>
0145 00000145: <Mov>: <Reg8: 3, Reg8: 16>
0148 00000148: <Jmp>: <Addr8: -96>  # Address: 000000e8
014a 0000014a: <Call4>: <Reg8: 17, Reg8: 14, Reg8: 0, Reg8: 13, Reg8: 17, Reg8: 16>
0151 00000151: <Mov>: <Reg8: 3, Reg8: 16>
0154 00000154: <Jmp>: <Addr8: -108>  # Address: 000000e8
0156 00000156: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
015b 0000015b: <Call2>: <Reg8: 6, Reg8: 3, Reg8: 4, Reg8: 5>
0160 00000160: <GetByIdShort>: <Reg8: 4, Reg8: 1, UInt8: 12, string_id: 41>  # String: 'StyleSheet' (Identifier)
0165 00000165: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 13, string_id: 118>  # String: 'create' (Identifier)
016a 0000016a: <NewObject>: <Reg8: 1>
016c 0000016c: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 4, UInt16: 4, UInt16: 3754, UInt16: 41968>  # Object: {'backgroundColor': null, 'alignItems': 'center', 'justifyContent': 'center', 'borderRadius': 50}
0176 00000176: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 14, string_id: 50>  # String: 'WHITE' (Identifier)
017b 0000017b: <PutById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 81>  # String: 'backgroundColor' (Identifier)
0181 00000181: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 33441>  # String: 'button' (Identifier)
0186 00000186: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 5, UInt16: 5, UInt16: 31309, UInt16: 59247>  # Object: {'position': 'absolute', 'right': 16, 'zIndex': 10, 'elevation': 10, 'top': '5%'}
0190 00000190: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 38937>  # String: 'screenCloseButton' (Identifier)
0195 00000195: <NewObject>: <Reg8: 5>
0197 00000197: <LoadConstString>: <Reg8: 6, string_id: 15533>  # String: 'flex-end' (String)
019b 0000019b: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 6, string_id: 73>  # String: 'alignSelf' (Identifier)
019f 0000019f: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 48861>  # String: 'alignEnd' (Identifier)
01a4 000001a4: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
01a9 000001a9: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
01af 000001af: <Ret>: <Reg8: 0>
```

### Function 19109 — retained listing (blinkmore.out)

```text
19109 0x5bbc4c 442 
0000 00000000: <LoadParam>: <Reg8: 10, UInt8: 2>
0003 00000003: <LoadParam>: <Reg8: 2, UInt8: 6>
0006 00000006: <LoadParam>: <Reg8: 11, UInt8: 7>
0009 00000009: <CreateEnvironment>: <Reg8: 0>
000b 0000000b: <CreateClosure>: <Reg8: 4, Reg8: 0, function_id: 19110>  # Function: [#19110 _interopRequireWildcard of 302 bytes]: 3 params @ offset 0x005443df
0010 00000010: <GetGlobalObject>: <Reg8: 0>
0012 00000012: <TryGetById>: <Reg8: 5, Reg8: 0, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0018 00000018: <GetByIdShort>: <Reg8: 3, Reg8: 5, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
001d 0000001d: <NewObject>: <Reg8: 1>
001f 0000001f: <LoadConstTrue>: <Reg8: 0>
0021 00000021: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 0, string_id: 252>  # String: 'value' (Identifier)
0025 00000025: <LoadConstString>: <Reg8: 0, string_id: 60>  # String: '__esModule' (Identifier)
0029 00000029: <Call4>: <Reg8: 0, Reg8: 3, Reg8: 5, Reg8: 2, Reg8: 0, Reg8: 1>
0030 00000030: <LoadConstUndefined>: <Reg8: 0>
0032 00000032: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0038 00000038: <LoadConstZero>: <Reg8: 1>
003a 0000003a: <GetByVal>: <Reg8: 1, Reg8: 11, Reg8: 1>
003e 0000003e: <Call2>: <Reg8: 1, Reg8: 10, Reg8: 0, Reg8: 1>
0043 00000043: <LoadConstUInt8>: <Reg8: 7, UInt8: 1>
0046 00000046: <GetByVal>: <Reg8: 3, Reg8: 11, Reg8: 7>
004a 0000004a: <Call2>: <Reg8: 3, Reg8: 10, Reg8: 0, Reg8: 3>
004f 0000004f: <Call2>: <Reg8: 6, Reg8: 4, Reg8: 0, Reg8: 3>
0054 00000054: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
0057 00000057: <GetByVal>: <Reg8: 3, Reg8: 11, Reg8: 3>
005b 0000005b: <Call2>: <Reg8: 3, Reg8: 10, Reg8: 0, Reg8: 3>
0060 00000060: <Call2>: <Reg8: 8, Reg8: 4, Reg8: 0, Reg8: 3>
0065 00000065: <GetByIdShort>: <Reg8: 4, Reg8: 1, UInt8: 3, string_id: 41>  # String: 'StyleSheet' (Identifier)
006a 0000006a: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 4, string_id: 118>  # String: 'create' (Identifier)
006f 0000006f: <NewObject>: <Reg8: 1>
0071 00000071: <NewObject>: <Reg8: 5>
0073 00000073: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 7, string_id: 137>  # String: 'flex' (Identifier)
0077 00000077: <GetByIdShort>: <Reg8: 7, Reg8: 6, UInt8: 5, string_id: 10>  # String: 'BLACK' (Identifier)
007c 0000007c: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 7, string_id: 81>  # String: 'backgroundColor' (Identifier)
0080 00000080: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 5, string_id: 117>  # String: 'container' (Identifier)
0084 00000084: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 2, UInt16: 2, UInt16: 28652, UInt16: 41943>  # Object: {'flex': 1, 'justifyContent': 'flex-end'}
008e 0000008e: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 47357>  # String: 'backgroundImage' (Identifier)
0093 00000093: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 4, UInt16: 4, UInt16: 31322, UInt16: 59284>  # Object: {'position': 'absolute', 'top': 12, 'right': 20, 'left': 0}
009d 0000009d: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 5, string_id: 220>  # String: 'safeArea' (Identifier)
00a1 000000a1: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 8, UInt16: 8, UInt16: 31339, UInt16: 41948>  # Object: {'alignSelf': 'flex-end', 'margin': 16, 'width': 40, 'height': 40, 'borderRadius': 20, 'backgroundColor': null, 'alignItems': 'center', 'justifyContent': 'center'}
00ab 000000ab: <LoadConstUInt8>: <Reg8: 9, UInt8: 16>
00ae 000000ae: <GetByIdShort>: <Reg8: 7, Reg8: 6, UInt8: 6, string_id: 50>  # String: 'WHITE' (Identifier)
00b3 000000b3: <PutById>: <Reg8: 5, Reg8: 7, UInt8: 2, string_id: 81>  # String: 'backgroundColor' (Identifier)
00b9 000000b9: <LoadConstString>: <Reg8: 7, string_id: 33796>  # String: 'center' (Identifier)
00bd 000000bd: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 39377>  # String: 'closeButton' (Identifier)
00c2 000000c2: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 5, UInt16: 5, UInt16: 2838, UInt16: 59304>  # Object: {'paddingHorizontal': 24, 'paddingTop': 28, 'paddingBottom': 32, 'borderTopLeftRadius': 0, 'borderTopRightRadius': 0}
00cc 000000cc: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 46697>  # String: 'bottomSheet' (Identifier)
00d1 000000d1: <NewObject>: <Reg8: 5>
00d3 000000d3: <GetByIdShort>: <Reg8: 12, Reg8: 8, UInt8: 7, string_id: 37>  # String: 'SEMI_BOLD' (Identifier)
00d8 000000d8: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 12, string_id: 139>  # String: 'fontFamily' (Identifier)
00dc 000000dc: <GetById>: <Reg8: 12, Reg8: 8, UInt8: 8, string_id: 33347>  # String: 'FONT_BIGGEST_BIG' (Identifier)
00e2 000000e2: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 12, string_id: 140>  # String: 'fontSize' (Identifier)
00e6 000000e6: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 7, string_id: 236>  # String: 'textAlign' (Identifier)
00ea 000000ea: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 181>  # String: 'marginBottom' (Identifier)
00ee 000000ee: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 5, string_id: 239>  # String: 'title' (Identifier)
00f2 000000f2: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 5, UInt16: 5, UInt16: 31351, UInt16: 58780>  # Object: {'fontFamily': null, 'fontSize': null, 'textAlign': 'center', 'lineHeight': 22, 'marginBottom': 28}
00fc 000000fc: <GetByIdShort>: <Reg8: 9, Reg8: 8, UInt8: 9, string_id: 34>  # String: 'REGULAR' (Identifier)
0101 00000101: <PutById>: <Reg8: 5, Reg8: 9, UInt8: 3, string_id: 139>  # String: 'fontFamily' (Identifier)
0107 00000107: <GetByIdShort>: <Reg8: 9, Reg8: 8, UInt8: 10, string_id: 20>  # String: 'FONT_BIG' (Identifier)
010c 0000010c: <PutById>: <Reg8: 5, Reg8: 9, UInt8: 4, string_id: 140>  # String: 'fontSize' (Identifier)
0112 00000112: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 46681>  # String: 'subtitle' (Identifier)
0117 00000117: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 5, UInt16: 5, UInt16: 31387, UInt16: 59325>  # Object: {'flexDirection': 'row', 'justifyContent': 'center', 'alignItems': 'center', 'flexWrap': 'wrap', 'marginTop': '10%'}
0121 00000121: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 52915>  # String: 'guestRow' (Identifier)
0126 00000126: <NewObject>: <Reg8: 5>
0128 00000128: <GetByIdShort>: <Reg8: 9, Reg8: 8, UInt8: 9, string_id: 34>  # String: 'REGULAR' (Identifier)
012d 0000012d: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 139>  # String: 'fontFamily' (Identifier)
0131 00000131: <LoadConstUInt8>: <Reg8: 9, UInt8: 3>
0134 00000134: <GetByVal>: <Reg8: 9, Reg8: 11, Reg8: 9>
0138 00000138: <Call2>: <Reg8: 9, Reg8: 10, Reg8: 0, Reg8: 9>
013d 0000013d: <GetByIdShort>: <Reg8: 9, Reg8: 9, UInt8: 11, string_id: 162>  # String: 'isTablet' (Identifier)
0142 00000142: <Call1>: <Reg8: 9, Reg8: 9, Reg8: 0>
0146 00000146: <JmpTrue>: <Addr8: 11, Reg8: 9>  # Address: 00000151
0149 00000149: <GetById>: <Reg8: 9, Reg8: 8, UInt8: 12, string_id: 49945>  # String: 'FONT_14' (Identifier)
014f 0000014f: <Jmp>: <Addr8: 7>  # Address: 00000156
0151 00000151: <GetByIdShort>: <Reg8: 9, Reg8: 8, UInt8: 10, string_id: 20>  # String: 'FONT_BIG' (Identifier)
0156 00000156: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 140>  # String: 'fontSize' (Identifier)
015a 0000015a: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 52914>  # String: 'guestPrompt' (Identifier)
015f 0000015f: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 9, UInt16: 9, UInt16: 31425, UInt16: 254>  # Object: {'position': 'absolute', 'top': 0, 'bottom': 0, 'left': 0, 'right': 0, 'justifyContent': 'center', 'alignItems': 'center', 'backgroundColor': 'rgba(255, 255, 255, 0.3)', 'zIndex': 9999}
0169 00000169: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 45059>  # String: 'loadingSpinner' (Identifier)
016e 0000016e: <NewObject>: <Reg8: 5>
0170 00000170: <GetByIdShort>: <Reg8: 9, Reg8: 8, UInt8: 9, string_id: 34>  # String: 'REGULAR' (Identifier)
0175 00000175: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 9, string_id: 139>  # String: 'fontFamily' (Identifier)
0179 00000179: <GetByIdShort>: <Reg8: 8, Reg8: 8, UInt8: 13, string_id: 21>  # String: 'FONT_SMALL' (Identifier)
017e 0000017e: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 8, string_id: 140>  # String: 'fontSize' (Identifier)
0182 00000182: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 7, string_id: 236>  # String: 'textAlign' (Identifier)
0186 00000186: <LoadConstString>: <Reg8: 7, string_id: 2716>  # String: '8%' (String)
018a 0000018a: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 7, string_id: 89>  # String: 'bottom' (Identifier)
018e 0000018e: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 43875>  # String: 'versionText' (Identifier)
0193 00000193: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 4, UInt16: 4, UInt16: 31445, UInt16: 59336>  # Object: {'backgroundColor': null, 'borderTopLeftRadius': 30, 'borderTopRightRadius': 30, 'paddingHorizontal': 24}
019d 0000019d: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 6, string_id: 50>  # String: 'WHITE' (Identifier)
01a2 000001a2: <PutById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 81>  # String: 'backgroundColor' (Identifier)
01a8 000001a8: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 51885>  # String: 'cardView' (Identifier)
01ad 000001ad: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
01b2 000001b2: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
01b8 000001b8: <Ret>: <Reg8: 0>
```

### Function 19110 — retained listing (blinkmore.out)

```text
19110 0x5443df 302 _interopRequireWildcard
0000 00000000: <LoadParam>: <Reg8: 0, UInt8: 1>
0003 00000003: <JmpFalse>: <Addr8: 14, Reg8: 0>  # Address: 00000011
0006 00000006: <GetByIdShort>: <Reg8: 1, Reg8: 0, UInt8: 1, string_id: 60>  # String: '__esModule' (Identifier)
000b 0000000b: <JmpTrueLong>: <Addr32: 289, Reg8: 1>  # Address: 0000012c
0011 00000011: <GetGlobalObject>: <Reg8: 12>
0013 00000013: <TryGetById>: <Reg8: 1, Reg8: 12, UInt8: 2, string_id: 28>  # String: 'Object' (Identifier)
0019 00000019: <GetByIdShort>: <Reg8: 11, Reg8: 1, UInt8: 3, string_id: 125>  # String: 'defineProperty' (Identifier)
001e 0000001e: <LoadConstNull>: <Reg8: 1>
0020 00000020: <NewObjectWithParent>: <Reg8: 1, Reg8: 1>
0023 00000023: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 0, string_id: 122>  # String: 'default' (Identifier)
0027 00000027: <TryGetById>: <Reg8: 2, Reg8: 12, UInt8: 2, string_id: 28>  # String: 'Object' (Identifier)
002d 0000002d: <LoadConstUndefined>: <Reg8: 10>
002f 0000002f: <Call2>: <Reg8: 2, Reg8: 2, Reg8: 10, Reg8: 0>
0034 00000034: <JStrictNotEqualLong>: <Addr32: 246, Reg8: 2, Reg8: 0>  # Address: 0000012a
003b 0000003b: <GetEnvironment>: <Reg8: 3, UInt8: 0>
003e 0000003e: <LoadFromEnvironment>: <Reg8: 2, Reg8: 3, UInt8: 0>
0042 00000042: <JmpTrue>: <Addr8: 19, Reg8: 2>  # Address: 00000055
0045 00000045: <GetByIdShort>: <Reg8: 4, Reg8: 12, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
004a 0000004a: <LoadConstString>: <Reg8: 5, string_id: 33403>  # String: 'function' (Identifier)
004e 0000004e: <TypeOf>: <Reg8: 4, Reg8: 4>
0051 00000051: <StrictNeq>: <Reg8: 2, Reg8: 5, Reg8: 4>
0055 00000055: <JmpTrue>: <Addr8: 33, Reg8: 2>  # Address: 00000076
0058 00000058: <TryGetById>: <Reg8: 2, Reg8: 12, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
005e 0000005e: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 5, string_id: 165>  # String: 'prototype' (Identifier)
0063 00000063: <CreateThis>: <Reg8: 4, Reg8: 4, Reg8: 2>
0067 00000067: <Mov>: <Reg8: 20, Reg8: 4>
006a 0000006a: <Construct>: <Reg8: 2, Reg8: 2, UInt8: 1>
006e 0000006e: <SelectObject>: <Reg8: 2, Reg8: 4, Reg8: 2>
0072 00000072: <StoreToEnvironment>: <Reg8: 3, UInt8: 0, Reg8: 2>
0076 00000076: <LoadFromEnvironment>: <Reg8: 2, Reg8: 3, UInt8: 0>
007a 0000007a: <JmpFalse>: <Addr8: 38, Reg8: 2>  # Address: 000000a0
007d 0000007d: <LoadFromEnvironment>: <Reg8: 4, Reg8: 3, UInt8: 0>
0081 00000081: <GetByIdShort>: <Reg8: 2, Reg8: 4, UInt8: 6, string_id: 147>  # String: 'has' (Identifier)
0086 00000086: <Call2>: <Reg8: 2, Reg8: 2, Reg8: 4, Reg8: 0>
008b 0000008b: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 0>
008f 0000008f: <JmpTrueLong>: <Addr32: 143, Reg8: 2>  # Address: 0000011e
0095 00000095: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
009a 0000009a: <Call3>: <Reg8: 2, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
00a0 000000a0: <Mov>: <Reg8: 8, Reg8: 0>
00a3 000000a3: <LoadConstString>: <Reg8: 4, string_id: 122>  # String: 'default' (Identifier)
00a7 000000a7: <LoadConstUndefined>: <Reg8: 2>
00a9 000000a9: <GetPNameList>: <Reg8: 9, Reg8: 8, Reg8: 7, Reg8: 6>
00ae 000000ae: <JmpUndefined>: <Addr8: 110, Reg8: 9>  # Address: 0000011c
00b1 000000b1: <GetNextPName>: <Reg8: 5, Reg8: 9, Reg8: 8, Reg8: 7, Reg8: 6>
00b7 000000b7: <JmpUndefined>: <Addr8: 101, Reg8: 5>  # Address: 0000011c
00ba 000000ba: <Mov>: <Reg8: 14, Reg8: 5>
00bd 000000bd: <StrictNeq>: <Reg8: 13, Reg8: 4, Reg8: 14>
00c1 000000c1: <JmpFalse>: <Addr8: 21, Reg8: 13>  # Address: 000000d6
00c4 000000c4: <NewObject>: <Reg8: 15>
00c6 000000c6: <GetByIdShort>: <Reg8: 16, Reg8: 15, UInt8: 8, string_id: 148>  # String: 'hasOwnProperty' (Identifier)
00cb 000000cb: <GetByIdShort>: <Reg8: 15, Reg8: 16, UInt8: 9, string_id: 91>  # String: 'call' (Identifier)
00d0 000000d0: <Call3>: <Reg8: 13, Reg8: 15, Reg8: 16, Reg8: 0, Reg8: 14>
00d6 000000d6: <JmpFalse>: <Addr8: -37, Reg8: 13>  # Address: 000000b1
00d9 000000d9: <Mov>: <Reg8: 13, Reg8: 11>
00dc 000000dc: <JmpFalse>: <Addr8: 20, Reg8: 13>  # Address: 000000f0
00df 000000df: <TryGetById>: <Reg8: 16, Reg8: 12, UInt8: 2, string_id: 28>  # String: 'Object' (Identifier)
00e5 000000e5: <GetByIdShort>: <Reg8: 15, Reg8: 16, UInt8: 10, string_id: 145>  # String: 'getOwnPropertyDescriptor' (Identifier)
00ea 000000ea: <Call3>: <Reg8: 13, Reg8: 15, Reg8: 16, Reg8: 0, Reg8: 14>
00f0 000000f0: <JmpFalse>: <Addr8: 19, Reg8: 13>  # Address: 00000103
00f3 000000f3: <GetByIdShort>: <Reg8: 15, Reg8: 13, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
00f8 000000f8: <JmpTrue>: <Addr8: 24, Reg8: 15>  # Address: 00000110
00fb 000000fb: <GetByIdShort>: <Reg8: 15, Reg8: 13, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
0100 00000100: <JmpTrue>: <Addr8: 16, Reg8: 15>  # Address: 00000110
0103 00000103: <GetByVal>: <Reg8: 15, Reg8: 0, Reg8: 14>
0107 00000107: <PutByVal>: <Reg8: 1, Reg8: 14, Reg8: 15>
010b 0000010b: <Mov>: <Reg8: 2, Reg8: 13>
010e 0000010e: <Jmp>: <Addr8: -93>  # Address: 000000b1
0110 00000110: <Call4>: <Reg8: 14, Reg8: 11, Reg8: 10, Reg8: 1, Reg8: 14, Reg8: 13>
0117 00000117: <Mov>: <Reg8: 2, Reg8: 13>
011a 0000011a: <Jmp>: <Addr8: -105>  # Address: 000000b1
011c 0000011c: <Ret>: <Reg8: 1>
011e 0000011e: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
0123 00000123: <Call2>: <Reg8: 2, Reg8: 2, Reg8: 3, Reg8: 0>
0128 00000128: <Ret>: <Reg8: 2>
012a 0000012a: <Ret>: <Reg8: 1>
012c 0000012c: <Ret>: <Reg8: 0>
```

### Function 19111 — retained listing (blinkmore.out)

```text
19111 0x5bbe06 220 
0000 00000000: <CreateEnvironment>: <Reg8: 1>
0002 00000002: <LoadParam>: <Reg8: 5, UInt8: 2>
0005 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
0008 00000008: <LoadParam>: <Reg8: 6, UInt8: 7>
000b 0000000b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 5>
000f 0000000f: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 6>
0013 00000013: <LoadConstZero>: <Reg8: 0>
0015 00000015: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 0>
0019 00000019: <LoadConstUndefined>: <Reg8: 0>
001b 0000001b: <Call2>: <Reg8: 4, Reg8: 5, Reg8: 0, Reg8: 3>
0020 00000020: <GetGlobalObject>: <Reg8: 3>
0022 00000022: <TryGetById>: <Reg8: 9, Reg8: 3, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0028 00000028: <GetByIdShort>: <Reg8: 8, Reg8: 9, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
002d 0000002d: <NewObject>: <Reg8: 7>
002f 0000002f: <LoadConstTrue>: <Reg8: 3>
0031 00000031: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 3, string_id: 252>  # String: 'value' (Identifier)
0035 00000035: <LoadConstString>: <Reg8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0039 00000039: <Call4>: <Reg8: 3, Reg8: 8, Reg8: 9, Reg8: 2, Reg8: 3, Reg8: 7>
0040 00000040: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 39337>  # String: 'usePostLoginFlow' (Identifier)
0046 00000046: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
0049 00000049: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
004d 0000004d: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
0052 00000052: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0057 00000057: <StoreToEnvironment>: <Reg8: 1, UInt8: 2, Reg8: 3>
005b 0000005b: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
005e 0000005e: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
0062 00000062: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
0067 00000067: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
006c 0000006c: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
0070 00000070: <LoadConstUInt8>: <Reg8: 3, UInt8: 3>
0073 00000073: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
0077 00000077: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
007c 0000007c: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0081 00000081: <StoreToEnvironment>: <Reg8: 1, UInt8: 4, Reg8: 3>
0085 00000085: <LoadConstUInt8>: <Reg8: 3, UInt8: 4>
0088 00000088: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
008c 0000008c: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
0091 00000091: <StoreToEnvironment>: <Reg8: 1, UInt8: 5, Reg8: 3>
0095 00000095: <LoadConstUInt8>: <Reg8: 3, UInt8: 5>
0098 00000098: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
009c 0000009c: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
00a1 000000a1: <StoreToEnvironment>: <Reg8: 1, UInt8: 6, Reg8: 3>
00a5 000000a5: <LoadConstUInt8>: <Reg8: 3, UInt8: 6>
00a8 000000a8: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
00ac 000000ac: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
00b1 000000b1: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00b6 000000b6: <StoreToEnvironment>: <Reg8: 1, UInt8: 7, Reg8: 3>
00ba 000000ba: <LoadConstUInt8>: <Reg8: 3, UInt8: 7>
00bd 000000bd: <GetByVal>: <Reg8: 3, Reg8: 6, Reg8: 3>
00c1 000000c1: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 0, Reg8: 3>
00c6 000000c6: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00cb 000000cb: <StoreToEnvironment>: <Reg8: 1, UInt8: 8, Reg8: 3>
00cf 000000cf: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 19112>  # Function: [#19112 usePostLoginFlow of 135 bytes]: 2 params @ offset 0x005bbee2
00d4 000000d4: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 39337>  # String: 'usePostLoginFlow' (Identifier)
00da 000000da: <Ret>: <Reg8: 0>
```

### Function 19112 — retained listing (blinkauth.out)

```text
19112 0x5bbee2 135 usePostLoginFlow
0000 00000000: <CreateEnvironment>: <Reg8: 4>
0002 00000002: <LoadParam>: <Reg8: 0, UInt8: 1>
0005 00000005: <GetByIdShort>: <Reg8: 0, Reg8: 0, UInt8: 1, string_id: 2>  # String: 't' (Identifier)
000a 0000000a: <StoreToEnvironment>: <Reg8: 4, UInt8: 0, Reg8: 0>
000e 0000000e: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0011 00000011: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 5>
0015 00000015: <GetByIdShort>: <Reg8: 2, Reg8: 1, UInt8: 2, string_id: 246>  # String: 'useContext' (Identifier)
001a 0000001a: <LoadFromEnvironment>: <Reg8: 3, Reg8: 0, UInt8: 0>
001e 0000001e: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 1>
0022 00000022: <LoadConstUInt8>: <Reg8: 0, UInt8: 8>
0025 00000025: <GetByVal>: <Reg8: 0, Reg8: 1, Reg8: 0>
0029 00000029: <LoadConstUndefined>: <Reg8: 1>
002b 0000002b: <Call2>: <Reg8: 0, Reg8: 3, Reg8: 1, Reg8: 0>
0030 00000030: <GetById>: <Reg8: 0, Reg8: 0, UInt8: 3, string_id: 49787>  # String: 'AuthContext' (Identifier)
0036 00000036: <Call2>: <Reg8: 0, Reg8: 2, Reg8: 1, Reg8: 0>
003b 0000003b: <StoreToEnvironment>: <Reg8: 4, UInt8: 1, Reg8: 0>
003f 0000003f: <CreateClosure>: <Reg8: 0, Reg8: 4, function_id: 19113>  # Function: [#19113  of 37 bytes]: 1 params @ offset 0x005bbf69
0044 00000044: <Call1>: <Reg8: 3, Reg8: 0, Reg8: 1>
0048 00000048: <CreateClosure>: <Reg8: 0, Reg8: 4, function_id: 19117>  # Function: [#19117  of 37 bytes]: 1 params @ offset 0x005bbff2
004d 0000004d: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 1>
0051 00000051: <StoreToEnvironment>: <Reg8: 4, UInt8: 2, Reg8: 0>
0055 00000055: <CreateClosure>: <Reg8: 0, Reg8: 4, function_id: 19123>  # Function: [#19123  of 37 bytes]: 1 params @ offset 0x005bc0b7
005a 0000005a: <Call1>: <Reg8: 2, Reg8: 0, Reg8: 1>
005e 0000005e: <CreateClosure>: <Reg8: 0, Reg8: 4, function_id: 19129>  # Function: [#19129  of 37 bytes]: 1 params @ offset 0x005bc319
0063 00000063: <Call1>: <Reg8: 1, Reg8: 0, Reg8: 1>
0067 00000067: <StoreToEnvironment>: <Reg8: 4, UInt8: 3, Reg8: 1>
006b 0000006b: <CreateClosure>: <Reg8: 0, Reg8: 4, function_id: 19140>  # Function: [#19140 handleBottomSheetButton of 99 bytes]: 1 params @ offset 0x005bc557
0070 00000070: <StoreToEnvironment>: <Reg8: 4, UInt8: 4, Reg8: 0>
0074 00000074: <NewObject>: <Reg8: 0>
0076 00000076: <PutNewOwnById>: <Reg8: 0, Reg8: 3, string_id: 35685>  # String: 'deviceRegistrationWithFCM' (Identifier)
007b 0000007b: <PutNewOwnById>: <Reg8: 0, Reg8: 2, string_id: 51949>  # String: 'checkSignupComplete' (Identifier)
0080 00000080: <PutNewOwnById>: <Reg8: 0, Reg8: 1, string_id: 52435>  # String: 'logOutDueMembershipTerminted' (Identifier)
0085 00000085: <Ret>: <Reg8: 0>
```

### Function 19813 — retained listing (blinkmore.out)

```text
19813 0x5d43ae 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 19814>  # Function: [#19814  of 9 bytes]: 1 params @ offset 0x005d43d3
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 19816>  # Function: [#19816 login of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 19814 — retained listing (blinkmore.out)

```text
19814 0x5d43d3 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 19815>  # Function: [#19815 ?anon_0_ of 901 bytes]: 1 params @ offset 0x005d43dc
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 19815 — retained listing (blinkmore.out)

```text
19815 0x5d43dc 901 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrueLong>: <Addr32: 894, Reg8: 1>  # Address: 00000382
000a 0000000a: <LoadConstUndefined>: <Reg8: 4>
000c 0000000c: <LoadConstUndefined>: <Reg8: 7>
000e 0000000e: <LoadConstUndefined>: <Reg8: 6>
0010 00000010: <LoadConstUndefined>: <Reg8: 11>
0012 00000012: <LoadConstUndefined>: <Reg8: 5>
0014 00000014: <LoadConstUndefined>: <Reg8: 9>
0016 00000016: <GetEnvironment>: <Reg8: 2, UInt8: 2>
0019 00000019: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 23>
001d 0000001d: <LoadConstTrue>: <Reg8: 1>
001f 0000001f: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
0024 00000024: <LoadConstString>: <Reg8: 13, string_id: 33288>  # String: '' (Identifier)
0028 00000028: <Mov>: <Reg8: 7, Reg8: 13>
002b 0000002b: <GetEnvironment>: <Reg8: 12, UInt8: 3>
002e 0000002e: <LoadFromEnvironment>: <Reg8: 3, Reg8: 12, UInt8: 0>
0032 00000032: <LoadFromEnvironment>: <Reg8: 10, Reg8: 12, UInt8: 1>
0036 00000036: <LoadConstUInt8>: <Reg8: 1, UInt8: 33>
0039 00000039: <GetByVal>: <Reg8: 1, Reg8: 10, Reg8: 1>
003d 0000003d: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
0042 00000042: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 1, string_id: 45665>  # String: 'getAppCheckToken' (Identifier)
0048 00000048: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 4>
004c 0000004c: <SaveGenerator>: <Addr8: 4>  # Address: 00000050
004e 0000004e: <Ret>: <Reg8: 1>
0050 00000050: <ResumeGenerator>: <Reg8: 1, Reg8: 3>
0053 00000053: <JmpTrueLong>: <Addr32: 495, Reg8: 3>  # Address: 00000242
0059 00000059: <Mov>: <Reg8: 5, Reg8: 1>
005c 0000005c: <LoadFromEnvironment>: <Reg8: 10, Reg8: 2, UInt8: 21>
0060 00000060: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 2>
0064 00000064: <Call3>: <Reg8: 3, Reg8: 10, Reg8: 4, Reg8: 1, Reg8: 3>
006a 0000006a: <SaveGenerator>: <Addr8: 4>  # Address: 0000006e
006c 0000006c: <Ret>: <Reg8: 3>
006e 0000006e: <ResumeGenerator>: <Reg8: 3, Reg8: 10>
0071 00000071: <JmpTrueLong>: <Addr32: 451, Reg8: 10>  # Address: 00000234
0077 00000077: <Mov>: <Reg8: 9, Reg8: 3>
007a 0000007a: <LoadFromEnvironment>: <Reg8: 15, Reg8: 12, UInt8: 0>
007e 0000007e: <LoadFromEnvironment>: <Reg8: 16, Reg8: 12, UInt8: 1>
0082 00000082: <LoadConstUInt8>: <Reg8: 14, UInt8: 26>
0085 00000085: <GetByVal>: <Reg8: 14, Reg8: 16, Reg8: 14>
0089 00000089: <Call2>: <Reg8: 14, Reg8: 15, Reg8: 4, Reg8: 14>
008e 0000008e: <GetById>: <Reg8: 15, Reg8: 14, UInt8: 2, string_id: 34774>  # String: 'sanitizeString' (Identifier)
0094 00000094: <LoadFromEnvironment>: <Reg8: 14, Reg8: 2, UInt8: 2>
0098 00000098: <Call2>: <Reg8: 14, Reg8: 15, Reg8: 4, Reg8: 14>
009d 0000009d: <Mov>: <Reg8: 10, Reg8: 14>
00a0 000000a0: <JmpTrue>: <Addr8: 6, Reg8: 14>  # Address: 000000a6
00a3 000000a3: <Mov>: <Reg8: 10, Reg8: 13>
00a6 000000a6: <Mov>: <Reg8: 7, Reg8: 10>
00a9 000000a9: <JmpTrueLong>: <Addr32: 247, Reg8: 5>  # Address: 000001a0
00af 000000af: <LoadFromEnvironment>: <Reg8: 10, Reg8: 12, UInt8: 0>
00b3 000000b3: <LoadFromEnvironment>: <Reg8: 13, Reg8: 12, UInt8: 1>
00b7 000000b7: <LoadConstUInt8>: <Reg8: 5, UInt8: 35>
00ba 000000ba: <GetByVal>: <Reg8: 5, Reg8: 13, Reg8: 5>
00be 000000be: <Call2>: <Reg8: 5, Reg8: 10, Reg8: 4, Reg8: 5>
00c3 000000c3: <GetById>: <Reg8: 10, Reg8: 5, UInt8: 3, string_id: 52005>  # String: 'clearLoginSession' (Identifier)
00c9 000000c9: <NewObject>: <Reg8: 5>
00cb 000000cb: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 17>
00cf 000000cf: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 45654>  # String: 'tokenRef' (Identifier)
00d4 000000d4: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 19>
00d8 000000d8: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 33359>  # String: 'setUserId' (Identifier)
00dd 000000dd: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 18>
00e1 000000e1: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 48114>  # String: 'setUpdatedToken' (Identifier)
00e6 000000e6: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 20>
00ea 000000ea: <PutNewOwnById>: <Reg8: 5, Reg8: 13, string_id: 48184>  # String: 'setTokenDetails' (Identifier)
00ef 000000ef: <Call2>: <Reg8: 5, Reg8: 10, Reg8: 4, Reg8: 5>
00f4 000000f4: <SaveGenerator>: <Addr8: 4>  # Address: 000000f8
00f6 000000f6: <Ret>: <Reg8: 5>
00f8 000000f8: <ResumeGenerator>: <Reg8: 5, Reg8: 10>
00fb 000000fb: <JmpTrueLong>: <Addr32: 151, Reg8: 10>  # Address: 00000192
0101 00000101: <LoadFromEnvironment>: <Reg8: 13, Reg8: 12, UInt8: 0>
0105 00000105: <LoadFromEnvironment>: <Reg8: 14, Reg8: 12, UInt8: 1>
0109 00000109: <LoadConstUInt8>: <Reg8: 10, UInt8: 31>
010c 0000010c: <GetByVal>: <Reg8: 10, Reg8: 14, Reg8: 10>
0110 00000110: <Call2>: <Reg8: 10, Reg8: 13, Reg8: 4, Reg8: 10>
0115 00000115: <GetById>: <Reg8: 13, Reg8: 10, UInt8: 4, string_id: 51855>  # String: 'captureLoginDebugInfo' (Identifier)
011b 0000011b: <NewObject>: <Reg8: 10>
011d 0000011d: <LoadConstString>: <Reg8: 14, string_id: 17423>  # String: 'KEYCLOAK_NO_TOKENS' (String)
0121 00000121: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 14, string_id: 166>  # String: 'type' (Identifier)
0125 00000125: <Mov>: <Reg8: 14, Reg8: 9>
0128 00000128: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 14, string_id: 132>  # String: 'error' (Identifier)
012c 0000012c: <Mov>: <Reg8: 14, Reg8: 7>
012f 0000012f: <PutNewOwnById>: <Reg8: 10, Reg8: 14, string_id: 34525>  # String: 'email' (Identifier)
0134 00000134: <LoadConstString>: <Reg8: 14, string_id: 17511>  # String: 'Keycloak returned no access or refresh token' (String)
0138 00000138: <PutNewOwnById>: <Reg8: 10, Reg8: 14, string_id: 35680>  # String: 'extraMessage' (Identifier)
013d 0000013d: <Call2>: <Reg8: 10, Reg8: 13, Reg8: 4, Reg8: 10>
0142 00000142: <SaveGenerator>: <Addr8: 4>  # Address: 00000146
0144 00000144: <Ret>: <Reg8: 10>
0146 00000146: <ResumeGenerator>: <Reg8: 10, Reg8: 13>
0149 00000149: <JmpTrue>: <Addr8: 59, Reg8: 13>  # Address: 00000184
014c 0000014c: <LoadFromEnvironment>: <Reg8: 12, Reg8: 12, UInt8: 9>
0150 00000150: <GetByIdShort>: <Reg8: 15, Reg8: 12, UInt8: 5, string_id: 0>  # String: 'Alert' (Identifier)
0155 00000155: <GetByIdShort>: <Reg8: 14, Reg8: 15, UInt8: 6, string_id: 71>  # String: 'alert' (Identifier)
015a 0000015a: <LoadFromEnvironment>: <Reg8: 16, Reg8: 2, UInt8: 1>
015e 0000015e: <LoadConstString>: <Reg8: 12, string_id: 37222>  # String: 'oopsOnly' (Identifier)
0162 00000162: <Call2>: <Reg8: 13, Reg8: 16, Reg8: 4, Reg8: 12>
0167 00000167: <LoadConstString>: <Reg8: 12, string_id: 42273>  # String: 'somethingWentWrong' (Identifier)
016b 0000016b: <Call2>: <Reg8: 12, Reg8: 16, Reg8: 4, Reg8: 12>
0170 00000170: <Call3>: <Reg8: 12, Reg8: 14, Reg8: 15, Reg8: 13, Reg8: 12>
0176 00000176: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 23>
017a 0000017a: <LoadConstFalse>: <Reg8: 12>
017c 0000017c: <Call2>: <Reg8: 12, Reg8: 13, Reg8: 4, Reg8: 12>
0181 00000181: <CompleteGenerator>: <>
0182 00000182: <Ret>: <Reg8: 4>
0184 00000184: <LoadFromEnvironment>: <Reg8: 13, Reg8: 2, UInt8: 23>
0188 00000188: <LoadConstFalse>: <Reg8: 12>
018a 0000018a: <Call2>: <Reg8: 12, Reg8: 13, Reg8: 4, Reg8: 12>
018f 0000018f: <CompleteGenerator>: <>
0190 00000190: <Ret>: <Reg8: 10>
0192 00000192: <LoadFromEnvironment>: <Reg8: 12, Reg8: 2, UInt8: 23>
0196 00000196: <LoadConstFalse>: <Reg8: 10>
0198 00000198: <Call2>: <Reg8: 10, Reg8: 12, Reg8: 4, Reg8: 10>
019d 0000019d: <CompleteGenerator>: <>
019e 0000019e: <Ret>: <Reg8: 5>
01a0 000001a0: <Mov>: <Reg8: 5, Reg8: 9>
01a3 000001a3: <LoadConstNull>: <Reg8: 10>
01a5 000001a5: <Eq>: <Reg8: 12, Reg8: 5, Reg8: 10>
01a9 000001a9: <LoadConstUndefined>: <Reg8: 5>
01ab 000001ab: <JmpTrue>: <Addr8: 12, Reg8: 12>  # Address: 000001b7
01ae 000001ae: <Mov>: <Reg8: 12, Reg8: 9>
01b1 000001b1: <GetById>: <Reg8: 5, Reg8: 12, UInt8: 7, string_id: 51321>  # String: 'accessToken' (Identifier)
01b7 000001b7: <Mov>: <Reg8: 6, Reg8: 5>
01ba 000001ba: <Mov>: <Reg8: 5, Reg8: 9>
01bd 000001bd: <Eq>: <Reg8: 10, Reg8: 5, Reg8: 10>
01c1 000001c1: <LoadConstUndefined>: <Reg8: 5>
01c3 000001c3: <JmpTrue>: <Addr8: 9, Reg8: 10>  # Address: 000001cc
01c6 000001c6: <GetById>: <Reg8: 5, Reg8: 9, UInt8: 8, string_id: 47335>  # String: 'refreshToken' (Identifier)
01cc 000001cc: <Mov>: <Reg8: 11, Reg8: 5>
01cf 000001cf: <Mov>: <Reg8: 5, Reg8: 6>
01d2 000001d2: <JmpFalse>: <Addr8: 65, Reg8: 5>  # Address: 00000213
01d5 000001d5: <Mov>: <Reg8: 5, Reg8: 11>
01d8 000001d8: <JmpFalse>: <Addr8: 59, Reg8: 5>  # Address: 00000213
01db 000001db: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 22>
01df 000001df: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 4>
01e3 000001e3: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 24>
01e7 000001e7: <Call1>: <Reg8: 5, Reg8: 5, Reg8: 4>
01eb 000001eb: <SaveGenerator>: <Addr8: 4>  # Address: 000001ef
01ed 000001ed: <Ret>: <Reg8: 5>
01ef 000001ef: <ResumeGenerator>: <Reg8: 5, Reg8: 9>
01f2 000001f2: <JmpTrue>: <Addr8: 52, Reg8: 9>  # Address: 00000226
01f5 000001f5: <LoadFromEnvironment>: <Reg8: 10, Reg8: 2, UInt8: 25>
01f9 000001f9: <Mov>: <Reg8: 9, Reg8: 6>
01fc 000001fc: <NewObject>: <Reg8: 6>
01fe 000001fe: <PutNewOwnById>: <Reg8: 6, Reg8: 11, string_id: 47335>  # String: 'refreshToken' (Identifier)
0203 00000203: <Call3>: <Reg8: 6, Reg8: 10, Reg8: 4, Reg8: 9, Reg8: 6>
0209 00000209: <SaveGenerator>: <Addr8: 4>  # Address: 0000020d
020b 0000020b: <Ret>: <Reg8: 6>
020d 0000020d: <ResumeGenerator>: <Reg8: 6, Reg8: 9>
0210 00000210: <JmpTrue>: <Addr8: 8, Reg8: 9>  # Address: 00000218
0213 00000213: <JmpLong>: <Addr32: 296>  # Address: 0000033b
0218 00000218: <LoadFromEnvironment>: <Reg8: 10, Reg8: 2, UInt8: 23>
021c 0000021c: <LoadConstFalse>: <Reg8: 9>
021e 0000021e: <Call2>: <Reg8: 9, Reg8: 10, Reg8: 4, Reg8: 9>
0223 00000223: <CompleteGenerator>: <>
0224 00000224: <Ret>: <Reg8: 6>
0226 00000226: <LoadFromEnvironment>: <Reg8: 9, Reg8: 2, UInt8: 23>
022a 0000022a: <LoadConstFalse>: <Reg8: 6>
022c 0000022c: <Call2>: <Reg8: 6, Reg8: 9, Reg8: 4, Reg8: 6>
0231 00000231: <CompleteGenerator>: <>
0232 00000232: <Ret>: <Reg8: 5>
0234 00000234: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 23>
0238 00000238: <LoadConstFalse>: <Reg8: 5>
023a 0000023a: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
023f 0000023f: <CompleteGenerator>: <>
0240 00000240: <Ret>: <Reg8: 3>
0242 00000242: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 23>
0246 00000246: <LoadConstFalse>: <Reg8: 3>
0248 00000248: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
024d 0000024d: <CompleteGenerator>: <>
024e 0000024e: <Ret>: <Reg8: 1>
0250 00000250: <Catch>: <Reg8: 8>
0252 00000252: <GetEnvironment>: <Reg8: 5, UInt8: 3>
0255 00000255: <LoadFromEnvironment>: <Reg8: 3, Reg8: 5, UInt8: 0>
0259 00000259: <LoadFromEnvironment>: <Reg8: 1, Reg8: 5, UInt8: 1>
025d 0000025d: <LoadConstUInt8>: <Reg8: 9, UInt8: 35>
0260 00000260: <GetByVal>: <Reg8: 1, Reg8: 1, Reg8: 9>
0264 00000264: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
0269 00000269: <GetById>: <Reg8: 3, Reg8: 1, UInt8: 3, string_id: 52005>  # String: 'clearLoginSession' (Identifier)
026f 0000026f: <NewObject>: <Reg8: 1>
0271 00000271: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 17>
0275 00000275: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 45654>  # String: 'tokenRef' (Identifier)
027a 0000027a: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 19>
027e 0000027e: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 33359>  # String: 'setUserId' (Identifier)
0283 00000283: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 18>
0287 00000287: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 48114>  # String: 'setUpdatedToken' (Identifier)
028c 0000028c: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 20>
0290 00000290: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 48184>  # String: 'setTokenDetails' (Identifier)
0295 00000295: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
029a 0000029a: <SaveGenerator>: <Addr8: 4>  # Address: 0000029e
029c 0000029c: <Ret>: <Reg8: 1>
029e 0000029e: <ResumeGenerator>: <Reg8: 1, Reg8: 3>
02a1 000002a1: <JmpTrueLong>: <Addr32: 196, Reg8: 3>  # Address: 00000365
02a7 000002a7: <LoadFromEnvironment>: <Reg8: 6, Reg8: 5, UInt8: 0>
02ab 000002ab: <LoadFromEnvironment>: <Reg8: 3, Reg8: 5, UInt8: 1>
02af 000002af: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 9>
02b3 000002b3: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
02b8 000002b8: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 9, string_id: 43023>  # String: 'isUserCancelledLogin' (Identifier)
02be 000002be: <Mov>: <Reg8: 3, Reg8: 8>
02c1 000002c1: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
02c6 000002c6: <JmpTrueLong>: <Addr32: 145, Reg8: 3>  # Address: 00000357
02cc 000002cc: <LoadFromEnvironment>: <Reg8: 6, Reg8: 5, UInt8: 0>
02d0 000002d0: <LoadFromEnvironment>: <Reg8: 9, Reg8: 5, UInt8: 1>
02d4 000002d4: <LoadConstUInt8>: <Reg8: 3, UInt8: 31>
02d7 000002d7: <GetByVal>: <Reg8: 3, Reg8: 9, Reg8: 3>
02db 000002db: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
02e0 000002e0: <GetById>: <Reg8: 6, Reg8: 3, UInt8: 4, string_id: 51855>  # String: 'captureLoginDebugInfo' (Identifier)
02e6 000002e6: <NewObject>: <Reg8: 3>
02e8 000002e8: <LoadConstString>: <Reg8: 9, string_id: 11253>  # String: 'KEYCLOAK_EXCEPTION' (String)
02ec 000002ec: <PutNewOwnByIdShort>: <Reg8: 3, Reg8: 9, string_id: 166>  # String: 'type' (Identifier)
02f0 000002f0: <PutNewOwnByIdShort>: <Reg8: 3, Reg8: 8, string_id: 132>  # String: 'error' (Identifier)
02f4 000002f4: <PutNewOwnById>: <Reg8: 3, Reg8: 7, string_id: 34525>  # String: 'email' (Identifier)
02f9 000002f9: <LoadConstString>: <Reg8: 7, string_id: 2960>  # String: 'signInMethod threw an exception' (String)
02fd 000002fd: <PutNewOwnById>: <Reg8: 3, Reg8: 7, string_id: 35680>  # String: 'extraMessage' (Identifier)
0302 00000302: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 4, Reg8: 3>
0307 00000307: <SaveGenerator>: <Addr8: 4>  # Address: 0000030b
0309 00000309: <Ret>: <Reg8: 3>
030b 0000030b: <ResumeGenerator>: <Reg8: 3, Reg8: 6>
030e 0000030e: <JmpTrue>: <Addr8: 59, Reg8: 6>  # Address: 00000349
0311 00000311: <LoadFromEnvironment>: <Reg8: 5, Reg8: 5, UInt8: 9>
0315 00000315: <GetByIdShort>: <Reg8: 8, Reg8: 5, UInt8: 5, string_id: 0>  # String: 'Alert' (Identifier)
031a 0000031a: <GetByIdShort>: <Reg8: 7, Reg8: 8, UInt8: 6, string_id: 71>  # String: 'alert' (Identifier)
031f 0000031f: <LoadFromEnvironment>: <Reg8: 9, Reg8: 2, UInt8: 1>
0323 00000323: <LoadConstString>: <Reg8: 5, string_id: 37222>  # String: 'oopsOnly' (Identifier)
0327 00000327: <Call2>: <Reg8: 6, Reg8: 9, Reg8: 4, Reg8: 5>
032c 0000032c: <LoadConstString>: <Reg8: 5, string_id: 42273>  # String: 'somethingWentWrong' (Identifier)
0330 00000330: <Call2>: <Reg8: 5, Reg8: 9, Reg8: 4, Reg8: 5>
0335 00000335: <Call3>: <Reg8: 5, Reg8: 7, Reg8: 8, Reg8: 6, Reg8: 5>
033b 0000033b: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 23>
033f 0000033f: <LoadConstFalse>: <Reg8: 5>
0341 00000341: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
0346 00000346: <CompleteGenerator>: <>
0347 00000347: <Ret>: <Reg8: 4>
0349 00000349: <LoadFromEnvironment>: <Reg8: 6, Reg8: 2, UInt8: 23>
034d 0000034d: <LoadConstFalse>: <Reg8: 5>
034f 0000034f: <Call2>: <Reg8: 5, Reg8: 6, Reg8: 4, Reg8: 5>
0354 00000354: <CompleteGenerator>: <>
0355 00000355: <Ret>: <Reg8: 3>
0357 00000357: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 23>
035b 0000035b: <LoadConstFalse>: <Reg8: 3>
035d 0000035d: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
0362 00000362: <CompleteGenerator>: <>
0363 00000363: <Ret>: <Reg8: 4>
0365 00000365: <LoadFromEnvironment>: <Reg8: 5, Reg8: 2, UInt8: 23>
0369 00000369: <LoadConstFalse>: <Reg8: 3>
036b 0000036b: <Call2>: <Reg8: 3, Reg8: 5, Reg8: 4, Reg8: 3>
0370 00000370: <CompleteGenerator>: <>
0371 00000371: <Ret>: <Reg8: 1>
0373 00000373: <Catch>: <Reg8: 1>
0375 00000375: <LoadFromEnvironment>: <Reg8: 3, Reg8: 2, UInt8: 23>
0379 00000379: <LoadConstFalse>: <Reg8: 2>
037b 0000037b: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 4, Reg8: 2>
0380 00000380: <Throw>: <Reg8: 1>
0382 00000382: <CompleteGenerator>: <>
0383 00000383: <Ret>: <Reg8: 0>
```

### Function 19816 — retained listing (blinkauth.out)

```text
19816 0x3f26dd 29 login
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 19817 — retained listing (blinkmore.out)

```text
19817 0x5d4761 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 19818>  # Function: [#19818  of 9 bytes]: 1 params @ offset 0x005d4786
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 19820>  # Function: [#19820 resendVerificationEmail of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 19818 — retained listing (blinkmore.out)

```text
19818 0x5d4786 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 19819>  # Function: [#19819 ?anon_0_ of 369 bytes]: 1 params @ offset 0x005d478f
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 20170 — retained listing (blinkauth.out)

```text
20170 0x5de645 430 Splash
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <LoadParam>: <Reg8: 2, UInt8: 1>
0005 00000005: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 2>
0009 00000009: <GetEnvironment>: <Reg8: 13, UInt8: 0>
000c 0000000c: <LoadFromEnvironment>: <Reg8: 1, Reg8: 13, UInt8: 3>
0010 00000010: <GetByIdShort>: <Reg8: 4, Reg8: 1, UInt8: 1, string_id: 246>  # String: 'useContext' (Identifier)
0015 00000015: <LoadFromEnvironment>: <Reg8: 5, Reg8: 13, UInt8: 0>
0019 00000019: <LoadFromEnvironment>: <Reg8: 3, Reg8: 13, UInt8: 1>
001d 0000001d: <LoadConstUInt8>: <Reg8: 1, UInt8: 11>
0020 00000020: <GetByVal>: <Reg8: 1, Reg8: 3, Reg8: 1>
0024 00000024: <LoadConstUndefined>: <Reg8: 3>
0026 00000026: <Call2>: <Reg8: 1, Reg8: 5, Reg8: 3, Reg8: 1>
002b 0000002b: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 2, string_id: 47377>  # String: 'LocationContext' (Identifier)
0031 00000031: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 3, Reg8: 1>
0036 00000036: <GetById>: <Reg8: 1, Reg8: 1, UInt8: 3, string_id: 46648>  # String: 'splashLoaded' (Identifier)
003c 0000003c: <StoreToEnvironment>: <Reg8: 0, UInt8: 1, Reg8: 1>
0040 00000040: <LoadFromEnvironment>: <Reg8: 1, Reg8: 13, UInt8: 9>
0044 00000044: <GetByIdShort>: <Reg8: 5, Reg8: 1, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0049 00000049: <LoadConstNull>: <Reg8: 1>
004b 0000004b: <Eq>: <Reg8: 1, Reg8: 2, Reg8: 1>
004f 0000004f: <LoadConstUndefined>: <Reg8: 4>
0051 00000051: <JmpTrue>: <Addr8: 8, Reg8: 1>  # Address: 00000059
0054 00000054: <GetByIdShort>: <Reg8: 4, Reg8: 2, UInt8: 5, string_id: 88>  # String: 'navigation' (Identifier)
0059 00000059: <NewObject>: <Reg8: 1>
005b 0000005b: <LoadConstString>: <Reg8: 6, string_id: 216>  # String: 'replace' (Identifier)
005f 0000005f: <PutNewOwnById>: <Reg8: 1, Reg8: 6, string_id: 35456>  # String: 'method' (Identifier)
0064 00000064: <Call3>: <Reg8: 1, Reg8: 5, Reg8: 3, Reg8: 4, Reg8: 1>
006a 0000006a: <StoreToEnvironment>: <Reg8: 0, UInt8: 2, Reg8: 1>
006e 0000006e: <CreateClosure>: <Reg8: 1, Reg8: 0, function_id: 20171>  # Function: [#20171 getAppLink of 26 bytes]: 2 params @ offset 0x005de7f3
0073 00000073: <StoreToEnvironment>: <Reg8: 0, UInt8: 3, Reg8: 1>
0077 00000077: <CreateClosure>: <Reg8: 1, Reg8: 0, function_id: 20172>  # Function: [#20172  of 37 bytes]: 1 params @ offset 0x005de80d
007c 0000007c: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 3>
0080 00000080: <StoreToEnvironment>: <Reg8: 0, UInt8: 4, Reg8: 1>
0084 00000084: <LoadFromEnvironment>: <Reg8: 1, Reg8: 13, UInt8: 0>
0088 00000088: <LoadFromEnvironment>: <Reg8: 4, Reg8: 13, UInt8: 1>
008c 0000008c: <LoadConstUInt8>: <Reg8: 5, UInt8: 15>
008f 0000008f: <GetByVal>: <Reg8: 5, Reg8: 4, Reg8: 5>
0093 00000093: <Call2>: <Reg8: 5, Reg8: 1, Reg8: 3, Reg8: 5>
0098 00000098: <GetById>: <Reg8: 7, Reg8: 5, UInt8: 6, string_id: 38425>  # String: 'useFocusEffect' (Identifier)
009e 0000009e: <LoadFromEnvironment>: <Reg8: 5, Reg8: 13, UInt8: 3>
00a2 000000a2: <GetByIdShort>: <Reg8: 10, Reg8: 5, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
00a7 000000a7: <GetByIdShort>: <Reg8: 9, Reg8: 10, UInt8: 7, string_id: 245>  # String: 'useCallback' (Identifier)
00ac 000000ac: <CreateClosure>: <Reg8: 8, Reg8: 0, function_id: 20176>  # Function: [#20176  of 37 bytes]: 1 params @ offset 0x005deb4e
00b1 000000b1: <NewArray>: <Reg8: 6, UInt16: 0>
00b5 000000b5: <Call3>: <Reg8: 6, Reg8: 9, Reg8: 10, Reg8: 8, Reg8: 6>
00bb 000000bb: <Call2>: <Reg8: 6, Reg8: 7, Reg8: 3, Reg8: 6>
00c0 000000c0: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 8, string_id: 247>  # String: 'useEffect' (Identifier)
00c5 000000c5: <GetByIdShort>: <Reg8: 6, Reg8: 2, UInt8: 5, string_id: 88>  # String: 'navigation' (Identifier)
00ca 000000ca: <NewArray>: <Reg8: 2, UInt16: 1>
00ce 000000ce: <PutOwnByIndex>: <Reg8: 2, Reg8: 6, UInt8: 0>
00d2 000000d2: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 20179>  # Function: [#20179  of 36 bytes]: 1 params @ offset 0x005deb73
00d7 000000d7: <Call3>: <Reg8: 0, Reg8: 5, Reg8: 3, Reg8: 0, Reg8: 2>
00dd 000000dd: <LoadFromEnvironment>: <Reg8: 11, Reg8: 13, UInt8: 11>
00e1 000000e1: <GetByIdShort>: <Reg8: 2, Reg8: 11, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
00e6 000000e6: <LoadConstUInt8>: <Reg8: 0, UInt8: 16>
00e9 000000e9: <GetByVal>: <Reg8: 0, Reg8: 4, Reg8: 0>
00ed 000000ed: <Call2>: <Reg8: 0, Reg8: 1, Reg8: 3, Reg8: 0>
00f2 000000f2: <GetById>: <Reg8: 1, Reg8: 0, UInt8: 10, string_id: 42945>  # String: 'SafeAreaView' (Identifier)
00f8 000000f8: <NewObject>: <Reg8: 0>
00fa 000000fa: <LoadConstFalse>: <Reg8: 14>
00fc 000000fc: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 14, string_id: 69>  # String: 'accessible' (Identifier)
0100 00000100: <NewObject>: <Reg8: 4>
0102 00000102: <LoadConstString>: <Reg8: 5, string_id: 19131>  # String: 'never' (String)
0106 00000106: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 5, string_id: 113>  # String: 'top' (Identifier)
010a 0000010a: <PutNewOwnById>: <Reg8: 0, Reg8: 4, string_id: 49536>  # String: 'forceInset' (Identifier)
010f 0000010f: <LoadFromEnvironment>: <Reg8: 12, Reg8: 13, UInt8: 10>
0113 00000113: <GetByIdShort>: <Reg8: 4, Reg8: 12, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0118 00000118: <GetByIdShort>: <Reg8: 4, Reg8: 4, UInt8: 11, string_id: 220>  # String: 'safeArea' (Identifier)
011d 0000011d: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 116>  # String: 'style' (Identifier)
0121 00000121: <LoadConstString>: <Reg8: 4, string_id: 12205>  # String: 'SafeAreaView parent view' (String)
0125 00000125: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 68>  # String: 'accessibilityLabel' (Identifier)
0129 00000129: <GetByIdShort>: <Reg8: 6, Reg8: 11, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
012e 0000012e: <LoadFromEnvironment>: <Reg8: 10, Reg8: 13, UInt8: 4>
0132 00000132: <GetByIdShort>: <Reg8: 5, Reg8: 10, UInt8: 12, string_id: 30>  # String: 'View' (Identifier)
0137 00000137: <NewObject>: <Reg8: 4>
0139 00000139: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 14, string_id: 69>  # String: 'accessible' (Identifier)
013d 0000013d: <GetByIdShort>: <Reg8: 9, Reg8: 11, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0142 00000142: <GetByIdShort>: <Reg8: 8, Reg8: 10, UInt8: 12, string_id: 30>  # String: 'View' (Identifier)
0147 00000147: <NewObject>: <Reg8: 7>
0149 00000149: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 14, string_id: 69>  # String: 'accessible' (Identifier)
014d 0000014d: <GetByIdShort>: <Reg8: 12, Reg8: 12, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
0152 00000152: <GetById>: <Reg8: 15, Reg8: 12, UInt8: 13, string_id: 39147>  # String: 'splashOuterView' (Identifier)
0158 00000158: <NewArray>: <Reg8: 12, UInt16: 1>
015c 0000015c: <PutOwnByIndex>: <Reg8: 12, Reg8: 15, UInt8: 0>
0160 00000160: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 12, string_id: 116>  # String: 'style' (Identifier)
0164 00000164: <GetByIdShort>: <Reg8: 12, Reg8: 11, UInt8: 9, string_id: 168>  # String: 'jsx' (Identifier)
0169 00000169: <GetById>: <Reg8: 11, Reg8: 10, UInt8: 14, string_id: 37081>  # String: 'Image' (Identifier)
016f 0000016f: <NewObject>: <Reg8: 10>
0171 00000171: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 14, string_id: 69>  # String: 'accessible' (Identifier)
0175 00000175: <LoadFromEnvironment>: <Reg8: 13, Reg8: 13, UInt8: 7>
0179 00000179: <GetByIdShort>: <Reg8: 13, Reg8: 13, UInt8: 4, string_id: 122>  # String: 'default' (Identifier)
017e 0000017e: <GetById>: <Reg8: 13, Reg8: 13, UInt8: 15, string_id: 50032>  # String: 'SPLASH_LOGO' (Identifier)
0184 00000184: <PutNewOwnByIdShort>: <Reg8: 10, Reg8: 13, string_id: 54>  # String: 'source' (Identifier)
0188 00000188: <Call3>: <Reg8: 10, Reg8: 12, Reg8: 3, Reg8: 11, Reg8: 10>
018e 0000018e: <PutNewOwnByIdShort>: <Reg8: 7, Reg8: 10, string_id: 98>  # String: 'children' (Identifier)
0192 00000192: <Call3>: <Reg8: 7, Reg8: 9, Reg8: 3, Reg8: 8, Reg8: 7>
0198 00000198: <PutNewOwnByIdShort>: <Reg8: 4, Reg8: 7, string_id: 98>  # String: 'children' (Identifier)
019c 0000019c: <Call3>: <Reg8: 4, Reg8: 6, Reg8: 3, Reg8: 5, Reg8: 4>
01a2 000001a2: <PutNewOwnByIdShort>: <Reg8: 0, Reg8: 4, string_id: 98>  # String: 'children' (Identifier)
01a6 000001a6: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 0>
01ac 000001ac: <Ret>: <Reg8: 0>
```

### Function 20173 — retained listing (blinkmore.out)

```text
20173 0x5de832 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 20174>  # Function: [#20174 ?anon_0_ of 787 bytes]: 1 params @ offset 0x005de83b
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 20175 — retained listing (blinkmore.out)

```text
20175 0x3f26dd 29 appUpdateCheck
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 20177 — retained listing (blinkmore.out)

```text
20177 0x365e8e 4 
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 20178 — retained listing (blinkmore.out)

```text
20178 0x365e8e 4 
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <Ret>: <Reg8: 0>
```

### Function 20180 — retained listing (blinkmore.out)

```text
20180 0x5deb97 37 
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 1>
0003 00000003: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 1>
0007 00000007: <JmpFalse>: <Addr8: 26, Reg8: 0>  # Address: 00000021
000a 0000000a: <GetEnvironment>: <Reg8: 0, UInt8: 2>
000d 0000000d: <LoadFromEnvironment>: <Reg8: 0, Reg8: 0, UInt8: 4>
0011 00000011: <GetById>: <Reg8: 1, Reg8: 0, UInt8: 1, string_id: 41960>  # String: 'BackHandler' (Identifier)
0017 00000017: <GetById>: <Reg8: 0, Reg8: 1, UInt8: 2, string_id: 37757>  # String: 'exitApp' (Identifier)
001d 0000001d: <Call1>: <Reg8: 0, Reg8: 0, Reg8: 1>
0021 00000021: <LoadConstUndefined>: <Reg8: 0>
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 20181 — retained listing (blinkmore.out)

```text
20181 0x5debbc 456 
0000 00000000: <LoadParam>: <Reg8: 4, UInt8: 2>
0003 00000003: <LoadParam>: <Reg8: 2, UInt8: 6>
0006 00000006: <LoadParam>: <Reg8: 3, UInt8: 7>
0009 00000009: <GetGlobalObject>: <Reg8: 16>
000b 0000000b: <TryGetById>: <Reg8: 6, Reg8: 16, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0011 00000011: <GetByIdShort>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0016 00000016: <NewObject>: <Reg8: 1>
0018 00000018: <LoadConstTrue>: <Reg8: 0>
001a 0000001a: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 0, string_id: 252>  # String: 'value' (Identifier)
001e 0000001e: <LoadConstString>: <Reg8: 0, string_id: 60>  # String: '__esModule' (Identifier)
0022 00000022: <Call4>: <Reg8: 0, Reg8: 5, Reg8: 6, Reg8: 2, Reg8: 0, Reg8: 1>
0029 00000029: <LoadConstUndefined>: <Reg8: 0>
002b 0000002b: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0031 00000031: <LoadConstZero>: <Reg8: 1>
0033 00000033: <GetByVal>: <Reg8: 1, Reg8: 3, Reg8: 1>
0037 00000037: <Call2>: <Reg8: 1, Reg8: 4, Reg8: 0, Reg8: 1>
003c 0000003c: <LoadConstUInt8>: <Reg8: 8, UInt8: 1>
003f 0000003f: <GetByVal>: <Reg8: 3, Reg8: 3, Reg8: 8>
0043 00000043: <Call2>: <Reg8: 5, Reg8: 4, Reg8: 0, Reg8: 3>
0048 00000048: <JmpFalse>: <Addr8: 17, Reg8: 5>  # Address: 00000059
004b 0000004b: <GetByIdShort>: <Reg8: 3, Reg8: 5, UInt8: 3, string_id: 60>  # String: '__esModule' (Identifier)
0050 00000050: <Mov>: <Reg8: 6, Reg8: 5>
0053 00000053: <JmpTrueLong>: <Addr32: 269, Reg8: 3>  # Address: 00000160
0059 00000059: <TryGetById>: <Reg8: 3, Reg8: 16, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
005f 0000005f: <GetByIdShort>: <Reg8: 15, Reg8: 3, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0064 00000064: <LoadConstNull>: <Reg8: 3>
0066 00000066: <NewObjectWithParent>: <Reg8: 14, Reg8: 3>
0069 00000069: <PutNewOwnByIdShort>: <Reg8: 14, Reg8: 5, string_id: 122>  # String: 'default' (Identifier)
006d 0000006d: <TryGetById>: <Reg8: 3, Reg8: 16, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
0073 00000073: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 0, Reg8: 5>
0078 00000078: <Mov>: <Reg8: 6, Reg8: 14>
007b 0000007b: <JStrictNotEqualLong>: <Addr32: 229, Reg8: 3, Reg8: 5>  # Address: 00000160
0082 00000082: <LoadConstUndefined>: <Reg8: 3>
0084 00000084: <JmpTrue>: <Addr8: 19, Reg8: 0>  # Address: 00000097
0087 00000087: <GetByIdShort>: <Reg8: 4, Reg8: 16, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
008c 0000008c: <LoadConstString>: <Reg8: 7, string_id: 33403>  # String: 'function' (Identifier)
0090 00000090: <TypeOf>: <Reg8: 4, Reg8: 4>
0093 00000093: <StrictNeq>: <Reg8: 3, Reg8: 7, Reg8: 4>
0097 00000097: <LoadConstUndefined>: <Reg8: 4>
0099 00000099: <JmpTrue>: <Addr8: 29, Reg8: 3>  # Address: 000000b6
009c 0000009c: <TryGetById>: <Reg8: 3, Reg8: 16, UInt8: 4, string_id: 51>  # String: 'WeakMap' (Identifier)
00a2 000000a2: <GetByIdShort>: <Reg8: 7, Reg8: 3, UInt8: 5, string_id: 165>  # String: 'prototype' (Identifier)
00a7 000000a7: <CreateThis>: <Reg8: 7, Reg8: 7, Reg8: 3>
00ab 000000ab: <Mov>: <Reg8: 24, Reg8: 7>
00ae 000000ae: <Construct>: <Reg8: 3, Reg8: 3, UInt8: 1>
00b2 000000b2: <SelectObject>: <Reg8: 4, Reg8: 7, Reg8: 3>
00b6 000000b6: <JmpFalse>: <Addr8: 30, Reg8: 4>  # Address: 000000d4
00b9 000000b9: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 6, string_id: 147>  # String: 'has' (Identifier)
00be 000000be: <Call2>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 5>
00c3 000000c3: <JmpTrueLong>: <Addr32: 147, Reg8: 3>  # Address: 00000156
00c9 000000c9: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
00ce 000000ce: <Call3>: <Reg8: 3, Reg8: 3, Reg8: 4, Reg8: 5, Reg8: 14>
00d4 000000d4: <Mov>: <Reg8: 12, Reg8: 5>
00d7 000000d7: <LoadConstString>: <Reg8: 7, string_id: 122>  # String: 'default' (Identifier)
00db 000000db: <LoadConstUndefined>: <Reg8: 3>
00dd 000000dd: <Mov>: <Reg8: 6, Reg8: 14>
00e0 000000e0: <GetPNameList>: <Reg8: 13, Reg8: 12, Reg8: 11, Reg8: 10>
00e5 000000e5: <JmpUndefined>: <Addr8: 123, Reg8: 13>  # Address: 00000160
00e8 000000e8: <Mov>: <Reg8: 6, Reg8: 14>
00eb 000000eb: <GetNextPName>: <Reg8: 9, Reg8: 13, Reg8: 12, Reg8: 11, Reg8: 10>
00f1 000000f1: <JmpUndefined>: <Addr8: 111, Reg8: 9>  # Address: 00000160
00f4 000000f4: <Mov>: <Reg8: 18, Reg8: 9>
00f7 000000f7: <StrictNeq>: <Reg8: 17, Reg8: 7, Reg8: 18>
00fb 000000fb: <JmpFalse>: <Addr8: 21, Reg8: 17>  # Address: 00000110
00fe 000000fe: <NewObject>: <Reg8: 19>
0100 00000100: <GetByIdShort>: <Reg8: 20, Reg8: 19, UInt8: 8, string_id: 148>  # String: 'hasOwnProperty' (Identifier)
0105 00000105: <GetByIdShort>: <Reg8: 19, Reg8: 20, UInt8: 9, string_id: 91>  # String: 'call' (Identifier)
010a 0000010a: <Call3>: <Reg8: 17, Reg8: 19, Reg8: 20, Reg8: 5, Reg8: 18>
0110 00000110: <JmpFalse>: <Addr8: -40, Reg8: 17>  # Address: 000000e8
0113 00000113: <Mov>: <Reg8: 17, Reg8: 15>
0116 00000116: <JmpFalse>: <Addr8: 20, Reg8: 17>  # Address: 0000012a
0119 00000119: <TryGetById>: <Reg8: 20, Reg8: 16, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
011f 0000011f: <GetByIdShort>: <Reg8: 19, Reg8: 20, UInt8: 10, string_id: 145>  # String: 'getOwnPropertyDescriptor' (Identifier)
0124 00000124: <Call3>: <Reg8: 17, Reg8: 19, Reg8: 20, Reg8: 5, Reg8: 18>
012a 0000012a: <JmpFalse>: <Addr8: 19, Reg8: 17>  # Address: 0000013d
012d 0000012d: <GetByIdShort>: <Reg8: 19, Reg8: 17, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
0132 00000132: <JmpTrue>: <Addr8: 24, Reg8: 19>  # Address: 0000014a
0135 00000135: <GetByIdShort>: <Reg8: 19, Reg8: 17, UInt8: 7, string_id: 63>  # String: 'set' (Identifier)
013a 0000013a: <JmpTrue>: <Addr8: 16, Reg8: 19>  # Address: 0000014a
013d 0000013d: <GetByVal>: <Reg8: 19, Reg8: 5, Reg8: 18>
0141 00000141: <PutByVal>: <Reg8: 14, Reg8: 18, Reg8: 19>
0145 00000145: <Mov>: <Reg8: 3, Reg8: 17>
0148 00000148: <Jmp>: <Addr8: -96>  # Address: 000000e8
014a 0000014a: <Call4>: <Reg8: 18, Reg8: 15, Reg8: 0, Reg8: 14, Reg8: 18, Reg8: 17>
0151 00000151: <Mov>: <Reg8: 3, Reg8: 17>
0154 00000154: <Jmp>: <Addr8: -108>  # Address: 000000e8
0156 00000156: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
015b 0000015b: <Call2>: <Reg8: 6, Reg8: 3, Reg8: 4, Reg8: 5>
0160 00000160: <GetById>: <Reg8: 5, Reg8: 1, UInt8: 12, string_id: 38695>  # String: 'Dimensions' (Identifier)
0166 00000166: <GetByIdShort>: <Reg8: 4, Reg8: 5, UInt8: 11, string_id: 143>  # String: 'get' (Identifier)
016b 0000016b: <LoadConstString>: <Reg8: 3, string_id: 33667>  # String: 'screen' (Identifier)
016f 0000016f: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 5, Reg8: 3>
0174 00000174: <GetByIdShort>: <Reg8: 7, Reg8: 3, UInt8: 13, string_id: 115>  # String: 'height' (Identifier)
0179 00000179: <GetByIdShort>: <Reg8: 4, Reg8: 1, UInt8: 14, string_id: 41>  # String: 'StyleSheet' (Identifier)
017e 0000017e: <GetByIdShort>: <Reg8: 3, Reg8: 4, UInt8: 15, string_id: 118>  # String: 'create' (Identifier)
0183 00000183: <NewObject>: <Reg8: 1>
0185 00000185: <NewObject>: <Reg8: 5>
0187 00000187: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 8, string_id: 137>  # String: 'flex' (Identifier)
018b 0000018b: <GetByIdShort>: <Reg8: 6, Reg8: 6, UInt8: 16, string_id: 10>  # String: 'BLACK' (Identifier)
0190 00000190: <PutNewOwnByIdShort>: <Reg8: 5, Reg8: 6, string_id: 81>  # String: 'backgroundColor' (Identifier)
0194 00000194: <PutNewOwnByIdShort>: <Reg8: 1, Reg8: 5, string_id: 220>  # String: 'safeArea' (Identifier)
0198 00000198: <NewObjectWithBuffer>: <Reg8: 5, UInt16: 3, UInt16: 3, UInt16: 32397, UInt16: 60996>  # Object: {'marginTop': null, 'justifyContent': 'space-around', 'alignItems': 'center'}
01a2 000001a2: <LoadConstDouble>: <Reg8: 6, Double: 0.4>
01ac 000001ac: <Mul>: <Reg8: 6, Reg8: 7, Reg8: 6>
01b0 000001b0: <PutById>: <Reg8: 5, Reg8: 6, UInt8: 2, string_id: 185>  # String: 'marginTop' (Identifier)
01b6 000001b6: <PutNewOwnById>: <Reg8: 1, Reg8: 5, string_id: 39147>  # String: 'splashOuterView' (Identifier)
01bb 000001bb: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 4, Reg8: 1>
01c0 000001c0: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
01c6 000001c6: <Ret>: <Reg8: 0>
```

### Function 20182 — retained listing (blinkmore.out)

```text
20182 0x5ded84 390 
0000 00000000: <CreateEnvironment>: <Reg8: 1>
0002 00000002: <LoadParam>: <Reg8: 4, UInt8: 2>
0005 00000005: <LoadParam>: <Reg8: 2, UInt8: 6>
0008 00000008: <LoadParam>: <Reg8: 5, UInt8: 7>
000b 0000000b: <StoreToEnvironment>: <Reg8: 1, UInt8: 0, Reg8: 4>
000f 0000000f: <StoreToEnvironment>: <Reg8: 1, UInt8: 1, Reg8: 5>
0013 00000013: <CreateClosure>: <Reg8: 7, Reg8: 1, function_id: 20183>  # Function: [#20183 _interopRequireWildcard of 302 bytes]: 3 params @ offset 0x003dc54d
0018 00000018: <LoadConstZero>: <Reg8: 0>
001a 0000001a: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 0>
001e 0000001e: <LoadConstUndefined>: <Reg8: 0>
0020 00000020: <Call2>: <Reg8: 6, Reg8: 4, Reg8: 0, Reg8: 3>
0025 00000025: <GetGlobalObject>: <Reg8: 3>
0027 00000027: <TryGetById>: <Reg8: 10, Reg8: 3, UInt8: 1, string_id: 28>  # String: 'Object' (Identifier)
002d 0000002d: <GetByIdShort>: <Reg8: 9, Reg8: 10, UInt8: 2, string_id: 125>  # String: 'defineProperty' (Identifier)
0032 00000032: <NewObject>: <Reg8: 8>
0034 00000034: <LoadConstTrue>: <Reg8: 3>
0036 00000036: <PutNewOwnByIdShort>: <Reg8: 8, Reg8: 3, string_id: 252>  # String: 'value' (Identifier)
003a 0000003a: <LoadConstString>: <Reg8: 3, string_id: 60>  # String: '__esModule' (Identifier)
003e 0000003e: <Call4>: <Reg8: 3, Reg8: 9, Reg8: 10, Reg8: 2, Reg8: 3, Reg8: 8>
0045 00000045: <PutById>: <Reg8: 2, Reg8: 0, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
004b 0000004b: <LoadConstUInt8>: <Reg8: 3, UInt8: 1>
004e 0000004e: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0052 00000052: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0057 00000057: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
005c 0000005c: <StoreToEnvironment>: <Reg8: 1, UInt8: 2, Reg8: 3>
0060 00000060: <LoadConstUInt8>: <Reg8: 3, UInt8: 2>
0063 00000063: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0067 00000067: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
006c 0000006c: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 0, Reg8: 3>
0071 00000071: <StoreToEnvironment>: <Reg8: 1, UInt8: 3, Reg8: 3>
0075 00000075: <LoadConstUInt8>: <Reg8: 3, UInt8: 3>
0078 00000078: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
007c 0000007c: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0081 00000081: <LoadConstUInt8>: <Reg8: 3, UInt8: 4>
0084 00000084: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0088 00000088: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
008d 0000008d: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0092 00000092: <StoreToEnvironment>: <Reg8: 1, UInt8: 4, Reg8: 3>
0096 00000096: <LoadConstUInt8>: <Reg8: 3, UInt8: 5>
0099 00000099: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
009d 0000009d: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00a2 000000a2: <Call2>: <Reg8: 3, Reg8: 7, Reg8: 0, Reg8: 3>
00a7 000000a7: <StoreToEnvironment>: <Reg8: 1, UInt8: 5, Reg8: 3>
00ab 000000ab: <LoadConstUInt8>: <Reg8: 3, UInt8: 6>
00ae 000000ae: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
00b2 000000b2: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00b7 000000b7: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
00bc 000000bc: <StoreToEnvironment>: <Reg8: 1, UInt8: 6, Reg8: 3>
00c0 000000c0: <LoadConstUInt8>: <Reg8: 3, UInt8: 7>
00c3 000000c3: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
00c7 000000c7: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00cc 000000cc: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
00d1 000000d1: <StoreToEnvironment>: <Reg8: 1, UInt8: 7, Reg8: 3>
00d5 000000d5: <LoadConstUInt8>: <Reg8: 3, UInt8: 8>
00d8 000000d8: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
00dc 000000dc: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00e1 000000e1: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
00e6 000000e6: <StoreToEnvironment>: <Reg8: 1, UInt8: 8, Reg8: 3>
00ea 000000ea: <LoadConstUInt8>: <Reg8: 3, UInt8: 9>
00ed 000000ed: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
00f1 000000f1: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
00f6 000000f6: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
00fb 000000fb: <StoreToEnvironment>: <Reg8: 1, UInt8: 9, Reg8: 3>
00ff 000000ff: <LoadConstUInt8>: <Reg8: 3, UInt8: 10>
0102 00000102: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0106 00000106: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
010b 0000010b: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0110 00000110: <LoadConstUInt8>: <Reg8: 3, UInt8: 11>
0113 00000113: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0117 00000117: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
011c 0000011c: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0121 00000121: <StoreToEnvironment>: <Reg8: 1, UInt8: 10, Reg8: 3>
0125 00000125: <LoadConstUInt8>: <Reg8: 3, UInt8: 12>
0128 00000128: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
012c 0000012c: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0131 00000131: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
0136 00000136: <StoreToEnvironment>: <Reg8: 1, UInt8: 11, Reg8: 3>
013a 0000013a: <LoadConstUInt8>: <Reg8: 3, UInt8: 13>
013d 0000013d: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0141 00000141: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
0146 00000146: <Call2>: <Reg8: 3, Reg8: 6, Reg8: 0, Reg8: 3>
014b 0000014b: <StoreToEnvironment>: <Reg8: 1, UInt8: 12, Reg8: 3>
014f 0000014f: <LoadConstUInt8>: <Reg8: 3, UInt8: 14>
0152 00000152: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0156 00000156: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
015b 0000015b: <StoreToEnvironment>: <Reg8: 1, UInt8: 13, Reg8: 3>
015f 0000015f: <LoadConstUInt8>: <Reg8: 3, UInt8: 15>
0162 00000162: <GetByVal>: <Reg8: 3, Reg8: 5, Reg8: 3>
0166 00000166: <Call2>: <Reg8: 3, Reg8: 4, Reg8: 0, Reg8: 3>
016b 0000016b: <GetById>: <Reg8: 3, Reg8: 3, UInt8: 3, string_id: 38682>  # String: 'createBottomTabNavigator' (Identifier)
0171 00000171: <Call1>: <Reg8: 3, Reg8: 3, Reg8: 0>
0175 00000175: <StoreToEnvironment>: <Reg8: 1, UInt8: 15, Reg8: 3>
0179 00000179: <CreateClosure>: <Reg8: 1, Reg8: 1, function_id: 20184>  # Function: [#20184 Dashboard of 1700 bytes]: 2 params @ offset 0x005def0a
017e 0000017e: <PutById>: <Reg8: 2, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0184 00000184: <Ret>: <Reg8: 0>
```

### Function 23257 — retained listing (blinklast.out)

```text
23257 0x67bd58 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 23258>  # Function: [#23258  of 9 bytes]: 1 params @ offset 0x0067bd7d
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 23260>  # Function: [#23260 onTokenExpire of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 23258 — retained listing (blinklast.out)

```text
23258 0x67bd7d 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 23259>  # Function: [#23259 ?anon_0_ of 26 bytes]: 1 params @ offset 0x0067bd86
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 23259 — retained listing (blinkextra.out)

```text
23259 0x67bd86 26 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrue>: <Addr8: 19, Reg8: 1>  # Address: 00000017
0007 00000007: <GetEnvironment>: <Reg8: 1, UInt8: 2>
000a 0000000a: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 45>
000e 0000000e: <LoadConstUndefined>: <Reg8: 1>
0010 00000010: <Call1>: <Reg8: 2, Reg8: 2, Reg8: 1>
0014 00000014: <CompleteGenerator>: <>
0015 00000015: <Ret>: <Reg8: 1>
0017 00000017: <CompleteGenerator>: <>
0018 00000018: <Ret>: <Reg8: 0>
```

### Function 23260 — retained listing (blinklast.out)

```text
23260 0x3f26dd 29 onTokenExpire
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

### Function 23263 — retained listing (blinkextra.out)

```text
23263 0x67bdfc 133 
0000 00000000: <GetEnvironment>: <Reg8: 3, UInt8: 1>
0003 00000003: <LoadFromEnvironment>: <Reg8: 0, Reg8: 3, UInt8: 6>
0007 00000007: <LoadConstNull>: <Reg8: 4>
0009 00000009: <Eq>: <Reg8: 1, Reg8: 0, Reg8: 4>
000d 0000000d: <LoadConstUndefined>: <Reg8: 0>
000f 0000000f: <LoadConstUndefined>: <Reg8: 2>
0011 00000011: <JmpTrue>: <Addr8: 19, Reg8: 1>  # Address: 00000024
0014 00000014: <LoadFromEnvironment>: <Reg8: 5, Reg8: 3, UInt8: 6>
0018 00000018: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
001d 0000001d: <Eq>: <Reg8: 1, Reg8: 5, Reg8: 4>
0021 00000021: <Mov>: <Reg8: 2, Reg8: 5>
0024 00000024: <JmpTrue>: <Addr8: 12, Reg8: 1>  # Address: 00000030
0027 00000027: <GetByIdShort>: <Reg8: 1, Reg8: 2, UInt8: 2, string_id: 99>  # String: 'close' (Identifier)
002c 0000002c: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 2>
0030 00000030: <LoadFromEnvironment>: <Reg8: 1, Reg8: 3, UInt8: 7>
0034 00000034: <Eq>: <Reg8: 1, Reg8: 1, Reg8: 4>
0038 00000038: <LoadConstUndefined>: <Reg8: 2>
003a 0000003a: <JmpTrue>: <Addr8: 19, Reg8: 1>  # Address: 0000004d
003d 0000003d: <LoadFromEnvironment>: <Reg8: 5, Reg8: 3, UInt8: 7>
0041 00000041: <GetByIdShort>: <Reg8: 5, Reg8: 5, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
0046 00000046: <Eq>: <Reg8: 1, Reg8: 5, Reg8: 4>
004a 0000004a: <Mov>: <Reg8: 2, Reg8: 5>
004d 0000004d: <JmpTrue>: <Addr8: 13, Reg8: 1>  # Address: 0000005a
0050 00000050: <GetById>: <Reg8: 1, Reg8: 2, UInt8: 3, string_id: 43479>  # String: 'dismiss' (Identifier)
0056 00000056: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 2>
005a 0000005a: <LoadFromEnvironment>: <Reg8: 1, Reg8: 3, UInt8: 25>
005e 0000005e: <Eq>: <Reg8: 1, Reg8: 1, Reg8: 4>
0062 00000062: <LoadConstUndefined>: <Reg8: 2>
0064 00000064: <JmpTrue>: <Addr8: 19, Reg8: 1>  # Address: 00000077
0067 00000067: <LoadFromEnvironment>: <Reg8: 3, Reg8: 3, UInt8: 25>
006b 0000006b: <GetByIdShort>: <Reg8: 3, Reg8: 3, UInt8: 1, string_id: 105>  # String: 'current' (Identifier)
0070 00000070: <Eq>: <Reg8: 1, Reg8: 3, Reg8: 4>
0074 00000074: <Mov>: <Reg8: 2, Reg8: 3>
0077 00000077: <JmpTrue>: <Addr8: 12, Reg8: 1>  # Address: 00000083
007a 0000007a: <GetByIdShort>: <Reg8: 1, Reg8: 2, UInt8: 2, string_id: 99>  # String: 'close' (Identifier)
007f 0000007f: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 2>
0083 00000083: <Ret>: <Reg8: 0>
```

### Function 23264 — retained listing (blinkextra.out)

```text
23264 0x5d986c 15 
0000 00000000: <GetEnvironment>: <Reg8: 0, UInt8: 0>
0003 00000003: <LoadFromEnvironment>: <Reg8: 1, Reg8: 0, UInt8: 29>
0007 00000007: <LoadConstUndefined>: <Reg8: 0>
0009 00000009: <Call1>: <Reg8: 1, Reg8: 1, Reg8: 0>
000d 0000000d: <Ret>: <Reg8: 0>
```

### Function 23265 — retained listing (blinkextra.out)

```text
23265 0x67be81 37 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 1>
0005 00000005: <LoadFromEnvironment>: <Reg8: 1, Reg8: 1, UInt8: 2>
0009 00000009: <GetByIdShort>: <Reg8: 3, Reg8: 1, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
000e 0000000e: <LoadConstUndefined>: <Reg8: 2>
0010 00000010: <CreateGeneratorClosure>: <Reg8: 1, Reg8: 0, function_id: 23266>  # Function: [#23266  of 9 bytes]: 1 params @ offset 0x0067bea6
0015 00000015: <Call2>: <Reg8: 1, Reg8: 3, Reg8: 2, Reg8: 1>
001a 0000001a: <StoreToEnvironment>: <Reg8: 0, UInt8: 0, Reg8: 1>
001e 0000001e: <CreateClosure>: <Reg8: 0, Reg8: 0, function_id: 23268>  # Function: [#23268 saveAppBuildVersion of 29 bytes]: 1 params @ offset 0x003f26dd
0023 00000023: <Ret>: <Reg8: 0>
```

### Function 23266 — retained listing (blinkextra.out)

```text
23266 0x67bea6 9 
0000 00000000: <CreateEnvironment>: <Reg8: 0>
0002 00000002: <CreateGenerator>: <Reg8: 0, Reg8: 0, function_id: 23267>  # Function: [#23267 ?anon_0_ of 79 bytes]: 1 params @ offset 0x0067beaf
0007 00000007: <Ret>: <Reg8: 0>
```

### Function 23267 — retained listing (blinkextra.out)

```text
23267 0x67beaf 79 ?anon_0_
0000 00000000: <StartGenerator>: <>
0001 00000001: <ResumeGenerator>: <Reg8: 0, Reg8: 1>
0004 00000004: <JmpTrue>: <Addr8: 72, Reg8: 1>  # Address: 0000004c
0007 00000007: <GetEnvironment>: <Reg8: 1, UInt8: 3>
000a 0000000a: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 7>
000e 0000000e: <GetByIdShort>: <Reg8: 3, Reg8: 2, UInt8: 1, string_id: 122>  # String: 'default' (Identifier)
0013 00000013: <GetById>: <Reg8: 2, Reg8: 3, UInt8: 2, string_id: 52604>  # String: 'getBuildNumber' (Identifier)
0019 00000019: <Call1>: <Reg8: 5, Reg8: 2, Reg8: 3>
001d 0000001d: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0021 00000021: <LoadFromEnvironment>: <Reg8: 2, Reg8: 1, UInt8: 1>
0025 00000025: <LoadConstUInt8>: <Reg8: 1, UInt8: 32>
0028 00000028: <GetByVal>: <Reg8: 2, Reg8: 2, Reg8: 1>
002c 0000002c: <LoadConstUndefined>: <Reg8: 1>
002e 0000002e: <Call2>: <Reg8: 2, Reg8: 3, Reg8: 1, Reg8: 2>
0033 00000033: <GetById>: <Reg8: 4, Reg8: 2, UInt8: 3, string_id: 48163>  # String: 'mmkvStorage' (Identifier)
0039 00000039: <GetById>: <Reg8: 3, Reg8: 4, UInt8: 4, string_id: 46330>  # String: 'setItem' (Identifier)
003f 0000003f: <LoadConstString>: <Reg8: 2, string_id: 17863>  # String: 'installedAppVersion' (String)
0043 00000043: <Call3>: <Reg8: 2, Reg8: 3, Reg8: 4, Reg8: 2, Reg8: 5>
0049 00000049: <CompleteGenerator>: <>
004a 0000004a: <Ret>: <Reg8: 1>
004c 0000004c: <CompleteGenerator>: <>
004d 0000004d: <Ret>: <Reg8: 0>
```

### Function 23268 — retained listing (blinkextra.out)

```text
23268 0x3f26dd 29 saveAppBuildVersion
0000 00000000: <LoadConstUndefined>: <Reg8: 0>
0002 00000002: <GetEnvironment>: <Reg8: 1, UInt8: 0>
0005 00000005: <LoadFromEnvironment>: <Reg8: 3, Reg8: 1, UInt8: 0>
0009 00000009: <GetByIdShort>: <Reg8: 2, Reg8: 3, UInt8: 1, string_id: 78>  # String: 'apply' (Identifier)
000e 0000000e: <ReifyArguments>: <Reg8: 0>
0010 00000010: <Mov>: <Reg8: 1, Reg8: 0>
0013 00000013: <LoadThisNS>: <Reg8: 0>
0015 00000015: <Call3>: <Reg8: 0, Reg8: 2, Reg8: 3, Reg8: 0, Reg8: 1>
001b 0000001b: <Ret>: <Reg8: 0>
```

## Appendix B. Original function-name discovery scan

This is an index of name matches, not a claim of decompilation.

```text
5044 0x4025df 1771 App
5079 0x3f26dd 29 initializeAppCheck
5091 0x403e8e 347 FirebaseMessagingModule
5256 0x40749b 144 FirebaseApp
5283 0x407fdd 447 NativeFirebaseError
5315 0x408c1a 87 FirebaseModule
5358 0x409e57 238 firebaseModuleWithArgs
5360 0x409fc8 475 firebaseModuleWithApp
5361 0x40a1a3 206 firebaseRootModuleProxy
5362 0x40a271 230 firebaseAppModuleProxy
5363 0x40a357 278 createFirebaseRoot
5366 0x40a4b3 28 getFirebaseRoot
6333 0x42683f 33 LOGIN
7229 0x440696 40 baseAssignIn
7392 0x4447d7 65 customDefaultsAssignIn
8185 0x4616a5 46 FirebaseAnalyticsModule
8210 0x4627b1 143 logLogin
8356 0x466fa2 19 logLogin
8393 0x4677a8 164 FirebaseConfigModule
12040 0x365e8e 4 logout
12043 0x3f26dd 29 signInMethod
12046 0x365e8e 4 logoutOnTokenExpire
12053 0x3f26dd 29 signInMethod
12079 0x3f26dd 29 logoutOnTokenExpire
12088 0x3f26dd 29 logoutMethod
12092 0x3f26dd 29 logoutAnonymousUser
12115 0x4ca15b 443 FirebaseAuthModule
12147 0x4ca99f 40 signInAnonymously
12149 0x4ca9de 109 signInWithPhoneNumber
12155 0x4cab25 52 resolveMultiFactorSignIn
12159 0x4cab89 48 signInWithEmailAndPassword
12161 0x4cabb9 44 signInWithCustomToken
12163 0x4cabe5 64 signInWithCredential
12167 0x4cac75 54 sendSignInLinkToEmail
12168 0x4cacab 90 isSignInWithEmailLink
12169 0x4cad05 48 signInWithEmailLink
12175 0x4cadac 23 fetchSignInMethodsForEmail
12180 0x4cae6b 54 signInWithPopup
12182 0x4caea1 54 signInWithRedirect
12248 0x4cc545 58 getIdToken
12357 0x409a12 29 fetchSignInMethodsForEmail
12358 0x4ce521 52 _fetchSignInMethodsForEmail
12366 0x4ce5f8 19 isSignInWithEmailLink
12373 0x4ce690 29 sendSignInLinkToEmail
12374 0x4ce6ad 52 _sendSignInLinkToEmail
12381 0x450348 29 signInAnonymously
12382 0x4ce775 52 _signInAnonymously
12385 0x450413 29 signInWithCredential
12386 0x4ce7cc 52 _signInWithCredential
12389 0x4ce827 29 signInWithCustomToken
12390 0x4ce844 52 _signInWithCustomToken
12393 0x4ce89f 29 signInWithEmailAndPassword
12394 0x4ce8bc 52 _signInWithEmailAndPassword
12397 0x4ce91b 29 signInWithEmailLink
12398 0x4ce938 52 _signInWithEmailLink
12401 0x3e6ae8 29 signInWithPhoneNumber
12402 0x4ce997 52 _signInWithPhoneNumber
12406 0x4cea11 29 signInWithPopup
12407 0x4cea2e 52 _signInWithPopup
12410 0x4cea8d 29 signInWithRedirect
12411 0x4ceaaa 52 _signInWithRedirect
12433 0x418968 29 getIdToken
12513 0x4cf71e 44 resolveSignIn
13026 0x365e8e 4 setSplashLoaded
13094 0x4df433 19 setSplashLoaded
13207 0x4e1530 59 clearAndLogout
13453 0x4e64bf 197 logout
13567 0x4e86aa 154 FirebasePerfModule
13637 0x4ea0a1 339 getAppCheckErrorMeaning
13642 0x3f26dd 29 getAppCheckToken
13665 0x3f26dd 29 getIdToken
13686 0x4eb3df 171 FirebaseAppCheckModule
13689 0x4eb4cf 34 newReactNativeFirebaseAppCheckProvider
13690 0x4eb4f1 578 initializeAppCheck
13701 0x368f16 31 ReactNativeFirebaseAppCheckProvider
13706 0x45079e 29 initializeAppCheck
13707 0x4ebacf 52 _initializeAppCheck
13716 0x4ebfe1 14 setLatestAppCheckFailure
13717 0x45ffa8 9 getLatestAppCheckFailure
13718 0x4ebfef 13 clearLatestAppCheckFailure
13719 0x39b5e2 14 setLatestAppCheckSuccess
13720 0x4ebffc 9 getLatestAppCheckSuccess
13740 0x3f26dd 29 captureLoginDebugInfo
15637 0x5439f4 191 RefreshTokenError
19101 0x3f26dd 29 handleLogin
19112 0x5bbee2 135 usePostLoginFlow
19139 0x3f26dd 29 logOutDueMembershipTerminted
19156 0x3f26dd 29 clearLoginSession
19157 0x5bcd0e 137 isUserCancelledLogin
19810 0x3f26dd 29 signInAnonymously
19816 0x3f26dd 29 login
20170 0x5de645 430 Splash
20227 0x3f26dd 29 logOutDueToUserNotFound
23132 0x3f26dd 29 logOutDueToUserNotFound
23274 0x3f26dd 29 logoutWhenAppUpdate
23279 0x3f26dd 29 logOutDueToTokenInvalid
23317 0x3f26dd 29 logOut
24967 0x3f26dd 29 logOutDueToUserNotFound
25670 0x3f26dd 29 logOutDueToUserNotFound
27081 0x3f26dd 29 logOut
27387 0x72542b 57 loginAndSendConfig
28846 0x3f26dd 29 logoutUser
28963 0x3f26dd 29 logoutHandler
28976 0x3f26dd 29 onClickLogout
29061 0x77757c 1386 CreateCode
29353 0x78d845 5746 Setting
```
