<p align="center">
  <img src="assets/readme-banner.svg" alt="lexcipher-sec: cryptographic law, enforced at runtime" width="100%">
</p>

Every security standard says the same things about cryptography: no MD5, no RSA-1024,
TLS 1.2 or newer, approved curves only. Writing that down is easy. Making every process on
every host obey it is not.

**lexcipher-sec turns a crypto standard into one signed policy and enforces it where the
crypto actually happens: inside the process.**

## How it works

<table>
  <tr><td width="56" align="center"><img src="assets/icon-policy.svg" width="40"></td><td><b>Policy as code.</b> A YAML profile is compiled into a signed binary policy (ECDSA P-384, with rollback protection and expiry).</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-provider.svg" width="40"></td><td><b>OpenSSL 3 provider.</b> Every OpenSSL 3 process loads it, and it allows, denies or audits each algorithm, key size and TLS parameter. No fork of OpenSSL, and no rebuild of your apps.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-cli.svg" width="40"></td><td><b>Native configuration.</b> System crypto policies, libssl settings and Java security properties are generated from the same policy, so every layer agrees.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-java.svg" width="40"></td><td><b>Java</b> <i>(planned)</i>. A generated <code>java.security</code>, plus a runtime agent for Java 8 through the latest release.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-audit.svg" width="40"></td><td><b>Audit.</b> Every decision is logged with the calling process, chained into a tamper-evident log, and exported as metrics.</td></tr>
</table>

<p align="center">
  <img src="assets/scene-allow.svg" width="32%" alt="allow">
  <img src="assets/scene-deny.svg" width="32%" alt="deny">
  <img src="assets/scene-audit.svg" width="32%" alt="audit">
</p>

## Any standard

A profile can follow a regulator, an industry framework or your own internal baseline.
lexcipher-sec doesn't decide what is secure. It makes sure that what you decided actually
holds, and it gives you the evidence.

## Principles

- **Fail closed.** If the policy is missing, unsigned, expired or older than the installed
  one, crypto stops instead of quietly running unchecked.
- **No crypto of our own.** The real implementations stay in OpenSSL and the JDK. We
  enforce; we don't reimplement.
- **One policy, many enforcement points.** The same signed policy drives the runtime checks
  and the generated configuration.
- **Evidence over promises.** Decisions are logged, and we document plainly what is
  enforced at runtime, what is enforced by configuration, and what is out of reach.

## Status

Early development; nothing has been released yet. The core runs and is tested against
OpenSSL 3.5, 3.6 and 4.0. Code will be published here once it's ready.

<p align="center">
  <img src="assets/scene-sign.svg" width="45%" alt="the Lex Owl signs the policy"><br>
  <sub>The Lex Owl: a barrister's wig for <i>lex</i>, keyhole eyes for <i>cipher</i>.</sub>
</p>
