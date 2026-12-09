<p align="center">
  <img src="assets/readme-banner.svg" alt="lexcipher-sec: cryptographic law, enforced at runtime" width="100%">
</p>

Every security standard says the same things about cryptography: no MD5, no RSA-1024,
TLS 1.2 or newer, approved curves only. Writing that down is easy. Making every process on
every host obey it is not.

**lexcipher-sec turns a crypto standard into one signed policy and enforces it where the
crypto actually happens: inside the process.**

## Projects

| Repository | What it does | Latest |
|---|---|---|
| [**lexcipher-openssl**](https://github.com/lexcipher-sec/lexcipher-openssl) | OpenSSL 3 provider, guard and tooling. It writes and signs the policy, and enforces it in every OpenSSL 3 process. | [0.3.1](https://github.com/lexcipher-sec/lexcipher-openssl/releases) |
| [**lexcipher-java**](https://github.com/lexcipher-sec/lexcipher-java) | Java agent. It applies the same policy to the JCA and Bouncy Castle, on Java 8 and later. | [0.1.0-alpha.5](https://github.com/lexcipher-sec/lexcipher-java/releases) |
| [renovate-config](https://github.com/lexcipher-sec/renovate-config) | The organization's dependency update policy. | |

## How it works

<table>
  <tr><td width="56" align="center"><img src="assets/icon-policy.svg" width="40"></td><td><b>Policy as code.</b> A YAML profile is compiled by <code>lexcipherctl</code> into a signed binary <code>policy.bin</code> (ECDSA P-384), with an epoch for rollback protection and an expiry. <code>lexcipherctl apply</code> installs it and refuses an older one.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-provider.svg" width="40"></td><td><b>OpenSSL 3 provider.</b> Loaded in front of <code>default</code> or <code>fips</code>, it allows, denies or audits each algorithm, key size, padding, curve, TLS group and signature algorithm, and the digests that sign certificate chains. No fork of OpenSSL, and no rebuild of your apps. An optional guard closes the paths a provider can't see: the deprecated low-level APIs, loading <code>default</code> directly, and <code>OPENSSL_CONF</code> overrides.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-java.svg" width="40"></td><td><b>Java agent.</b> <code>-javaagent:lexcipher-agent.jar</code> decides every algorithm and key at the point the JCA or Bouncy Castle picks it, using the same policy and the same rule engine as OpenSSL. A denied call fails with the exception the API already declares. It is tested on Temurin 8, 11, 17, 21, 25 and 26, inside Keycloak and in a Spring Boot 3 application.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-cli.svg" width="40"></td><td><b>Native configuration.</b> The same policy generates system crypto policies, libssl settings (protocol versions, cipher suites) and <code>java.security</code> properties, so every layer agrees, including JVMs that can't run the agent.</td></tr>
  <tr><td width="56" align="center"><img src="assets/icon-audit.svg" width="40"></td><td><b>Audit.</b> Every rule can run in <code>audit</code> mode before it is enforced. <code>lexcipher-auditd</code> collects each decision with the calling process, writes a hash-chained log and exports Prometheus metrics.</td></tr>
</table>

<p align="center">
  <img src="assets/scene-allow.svg" width="32%" alt="allow">
  <img src="assets/scene-deny.svg" width="32%" alt="deny">
  <img src="assets/scene-audit.svg" width="32%" alt="audit">
</p>

## Where it runs

- **OpenSSL 3.5, 3.6 and 4.0.** Packages for EL10 (AlmaLinux, Rocky, RHEL 10) and Debian 13 on
  x86_64 and arm64, tarballs for other distributions, and a container image
  (`ghcr.io/lexcipher-sec/lexcipher-openssl`). The default and FIPS backends and pkcs11-provider
  are tested.
- **Java 8 to 26** on glibc and Alpine (musl), with RPM, DEB and APK packages, or a tarball
  for images without a package manager.
- **Kubernetes and OpenShift.** `policy.bin` reaches a non-root Pod without privileges: baked
  into the image, or from a `Secret` or `ConfigMap` with `subPath`
  ([guide](https://github.com/lexcipher-sec/lexcipher-java/blob/main/docs/kubernetes.md)). Both
  projects check each pattern on a kind cluster in CI.
- **Supply chain.** Every release file has a SHA-256 checksum and a build provenance attestation
  (`gh attestation verify <file> -R lexcipher-sec/<repo>`).

## Any standard

A profile can follow a regulator, an industry framework or your own internal baseline.
lexcipher-sec doesn't decide what is secure. It makes sure that what you decided actually
holds, and it gives you the evidence. The example policies are starting points, not
compliance claims.

## Principles

- **Fail closed.** If the policy is missing, unsigned, expired, corrupted or older than the
  installed one, crypto stops instead of quietly running unchecked.
- **No crypto of our own.** The real implementations stay in OpenSSL, the JDK and Bouncy
  Castle. We enforce; we don't reimplement.
- **One policy, many enforcement points.** The same signed policy drives the OpenSSL provider,
  the Java agent and the generated configuration.
- **Audit first.** Roll out in `audit` mode, see what applications really use, then enforce.
- **Evidence over promises.** Decisions are logged, and each project documents plainly what
  is enforced at runtime, what is enforced by configuration, and what is out of reach.

## Status

Pre-release (0.x). Both projects work and are tested in CI on every pull request, but the
policy format, the YAML schema and the CLIs may still change between minor releases; each
project's changelog lists the breaking changes and the upgrade order.

lexcipher-openssl 0.3.x and lexcipher-java 0.1.0-alpha.4 and later share policy format v3, so one
`policy.bin` serves both. Earlier releases use format v2 (lexcipher-openssl 0.2.x,
lexcipher-java up to 0.1.0-alpha.3); upgrade the two together.

Please report vulnerabilities privately, as described in each repository's `SECURITY.md`.

<p align="center">
  <img src="assets/scene-sign.svg" width="45%" alt="the Lex Owl signs the policy"><br>
  <sub>The Lex Owl: a barrister's wig for <i>lex</i>, keyhole eyes for <i>cipher</i>.</sub>
</p>
