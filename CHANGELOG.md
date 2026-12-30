## [6.2.0](https://github.com/timo-reymann/nginx-spa/compare/6.1.0...6.2.0) (2026-12-30)

### Features

* Serve text responses with utf-8 charset ([#51](https://github.com/timo-reymann/nginx-spa/issues/51)) ([ee99201](https://github.com/timo-reymann/nginx-spa/commit/ee9920148b50e48bf6c15cbccfae3573159549a2))

## [6.1.0](https://github.com/timo-reymann/nginx-spa/compare/6.0.4...6.1.0) (2026-10-25)

### Features

* Enable ranges ([6561757](https://github.com/timo-reymann/nginx-spa/commit/6561757698d598e7d59cfac9e859fa514f5939ce))

## [6.0.4](https://github.com/timo-reymann/nginx-spa/compare/6.0.3...6.0.4) (2026-10-23)

### Bug Fixes

* Trigger release ([f48b154](https://github.com/timo-reymann/nginx-spa/commit/f48b1543a6ea4a856ea1966d3d1648600c711dee))

## [6.0.3](https://github.com/timo-reymann/nginx-spa/compare/6.0.2...6.0.3) (2026-10-23)

### Bug Fixes

* **nginx:** Update to 1.31.8 ([#49](https://github.com/timo-reymann/nginx-spa/issues/49)) ([e299627](https://github.com/timo-reymann/nginx-spa/commit/e299627df2a968d8fc0295d2ff52923b3238f907))

## [6.0.2](https://github.com/timo-reymann/nginx-spa/compare/6.0.1...6.0.2) (2026-07-07)

### Bug Fixes

* USER statement to nonroot ([824eb62](https://github.com/timo-reymann/nginx-spa/commit/824eb62c2aeffe53b451bf50b81924614a11e501))

## [6.0.1](https://github.com/timo-reymann/nginx-spa/compare/6.0.0...6.0.1) (2026-07-07)

### Bug Fixes

* FIx user ([f7106e5](https://github.com/timo-reymann/nginx-spa/commit/f7106e59215302e2a4b2369da177e95716561960))

## [6.0.0](https://github.com/timo-reymann/nginx-spa/compare/5.4.2...6.0.0) (2026-07-07)

### ⚠ BREAKING CHANGES

* The http_ssl module is no longer compiled into nginx. Users who relied on custom /etc/nginx/conf.d/*.conf snippets to enable HTTPS directly must now terminate TLS at a reverse proxy.

Co-Authored-By: deepseek-v4-flash <noreply@opencode.ai>

### Features

* remove OpenSSL (nginx built without http_ssl_module) ([6aa9d43](https://github.com/timo-reymann/nginx-spa/commit/6aa9d43e1b78f71ff26273304268549eb5eff91c))

## [5.4.2](https://github.com/timo-reymann/nginx-spa/compare/5.4.1...5.4.2) (2026-07-07)

### Bug Fixes

* Replace dropped libpcre3-dev with libpcre2-dev for Ubuntu 26.04 ([c3c3407](https://github.com/timo-reymann/nginx-spa/commit/c3c34074877cfe5ff22b6e02479b8ab783ebd903))

## [5.4.1](https://github.com/timo-reymann/nginx-spa/compare/5.4.0...5.4.1) (2026-07-07)

### Bug Fixes

* Use latest ubuntu lts ([81bed22](https://github.com/timo-reymann/nginx-spa/commit/81bed2255442da2e36000c9dafa20bd5841e9ee9))

## [5.4.0](https://github.com/timo-reymann/nginx-spa/compare/5.3.0...5.4.0) (2026-05-02)

### Features

* Use custom base imag ([c0855ba](https://github.com/timo-reymann/nginx-spa/commit/c0855ba1392208a3cd7d61779672665b00f852a7))

## [5.3.0](https://github.com/timo-reymann/nginx-spa/compare/5.2.2...5.3.0) (2026-03-29)

### Features

* add ARM64 support to CI/CD workflow ([ebf407a](https://github.com/timo-reymann/nginx-spa/commit/ebf407a3c5d8512dd5f853e4f19d975371f8d314))

## [5.2.2](https://github.com/timo-reymann/nginx-spa/compare/5.2.1...5.2.2) (2026-03-28)

### Bug Fixes

* Fix AS casing ([9b96e5a](https://github.com/timo-reymann/nginx-spa/commit/9b96e5a680e0528e5f1bbc37c646cee23f5e7259))

## [5.2.1](https://github.com/timo-reymann/nginx-spa/compare/5.2.0...5.2.1) (2026-03-28)

### Bug Fixes

* Optimize container layers and reformat ([55480ee](https://github.com/timo-reymann/nginx-spa/commit/55480eefee93c58ba1cf16b51e4b4b5f73f82ab2))

## [5.2.0](https://github.com/timo-reymann/nginx-spa/compare/5.1.0...5.2.0) (2026-03-01)

### Features

* Add SBOM ([5f9252c](https://github.com/timo-reymann/nginx-spa/commit/5f9252c3746dcfee8a9b46db1435b6a5b9557a9c))

## [5.1.0](https://github.com/timo-reymann/nginx-spa/compare/5.0.1...5.1.0) (2026-02-26)

### Features

* Add NOTICE ([e60f19f](https://github.com/timo-reymann/nginx-spa/commit/e60f19f254c52c2a4ba6b24df50659c34956fc08))

## [5.0.1](https://github.com/timo-reymann/nginx-spa/compare/5.0.0...5.0.1) (2026-02-14)

### Bug Fixes

* Fix dockerfile license label ([a807bed](https://github.com/timo-reymann/nginx-spa/commit/a807bed2955b334003e07ff26d62ffc9f214e658))

## [5.0.0](https://github.com/timo-reymann/nginx-spa/compare/4.4.0...5.0.0) (2026-02-14)

### ⚠ BREAKING CHANGES

* Use BSD 2-Clsue LICENSE

### Features

* Use BSD 2-Clsue LICENSE ([33c3999](https://github.com/timo-reymann/nginx-spa/commit/33c3999aa899ecb29de6824f82b718752ccb8b02))

## [4.4.0](https://github.com/timo-reymann/nginx-spa/compare/4.3.5...4.4.0) (2025-09-20)

### Features

* Upgrade to nginx 1.29.1 ([5dcebb7](https://github.com/timo-reymann/nginx-spa/commit/5dcebb7aa77622b26ad692bba2c4414c0d54edb5))

## [4.3.5](https://github.com/timo-reymann/nginx-spa/compare/4.3.4...4.3.5) (2024-09-03)

### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.3.2 ([#25](https://github.com/timo-reymann/nginx-spa/issues/25)) ([92046c8](https://github.com/timo-reymann/nginx-spa/commit/92046c8eb36e62574b040ac2740fb993ac773a17))

## [4.3.4](https://github.com/timo-reymann/nginx-spa/compare/4.3.3...4.3.4) (2024-06-09)


### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.3.1 ([#24](https://github.com/timo-reymann/nginx-spa/issues/24)) ([049b01d](https://github.com/timo-reymann/nginx-spa/commit/049b01d39b702b6fc618c4039ab3c2277844927c))

## [4.3.3](https://github.com/timo-reymann/nginx-spa/compare/4.3.2...4.3.3) (2024-01-30)


### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.2.1 ([#22](https://github.com/timo-reymann/nginx-spa/issues/22)) ([b550bcd](https://github.com/timo-reymann/nginx-spa/commit/b550bcd23ef0528b31d5aca492175cfd8b6f5156))

## [4.3.2](https://github.com/timo-reymann/nginx-spa/compare/4.3.1...4.3.2) (2023-11-23)


### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.2.0 ([#21](https://github.com/timo-reymann/nginx-spa/issues/21)) ([2ec23ae](https://github.com/timo-reymann/nginx-spa/commit/2ec23ae5da532d464f5d33f0faf8e8485703ca16))

## [4.3.1](https://github.com/timo-reymann/nginx-spa/compare/4.3.0...4.3.1) (2023-10-24)


### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.1.4 ([#20](https://github.com/timo-reymann/nginx-spa/issues/20)) ([d34c05d](https://github.com/timo-reymann/nginx-spa/commit/d34c05d0bf4dc16eb0c7177be2ef228423aa66b2))

## [4.3.0](https://github.com/timo-reymann/nginx-spa/compare/4.2.0...4.3.0) (2023-10-20)


### Features

* Add oci labels ([bc65c43](https://github.com/timo-reymann/nginx-spa/commit/bc65c43d8bad6ffb3da2794e3f20d07ec6550c62))

## [4.2.0](https://github.com/timo-reymann/nginx-spa/compare/4.1.1...4.2.0) (2023-10-03)


### Features

* Allow custom configuration snippets ([de5c1de](https://github.com/timo-reymann/nginx-spa/commit/de5c1dec0ac355b155f680b7dcf8faf7b6aa04a2))

## [4.1.1](https://github.com/timo-reymann/nginx-spa/compare/4.1.0...4.1.1) (2023-09-20)


### Bug Fixes

* **deps:** update dependency openssl/openssl to openssl-3.1.3 ([#19](https://github.com/timo-reymann/nginx-spa/issues/19)) ([701da13](https://github.com/timo-reymann/nginx-spa/commit/701da13f02c13aaa13a17f174e82f39ecf20f0c6))

## [4.1.0](https://github.com/timo-reymann/nginx-spa/compare/4.0.0...4.1.0) (2023-09-09)


### Features

* Upgrade to openssl 3.1.2 ([2fc834a](https://github.com/timo-reymann/nginx-spa/commit/2fc834a0d6135525fc226cd18ffef308ec2b183f))

## [4.0.0](https://github.com/timo-reymann/nginx-spa/compare/3.0.0...4.0.0) (2023-09-09)


### ⚠ BREAKING CHANGES

* The build is now based on distroless and contains only the bare minimum required for the use case of static file hosting

### Features

* Add renovate for openssl sources ([17493d7](https://github.com/timo-reymann/nginx-spa/commit/17493d7a277161157f050065bb6dbe89b624b49e))
* Build nginx from source ([d851bcc](https://github.com/timo-reymann/nginx-spa/commit/d851bccd402c3afebb33d490fa1b95900fc4f776))

## [3.0.0](https://github.com/timo-reymann/nginx-spa/compare/2.3.1...3.0.0) (2023-09-08)


### ⚠ BREAKING CHANGES

* Users might depend on the removed libs, folders for some reason.

### Features

* Strip image ([92a3d2d](https://github.com/timo-reymann/nginx-spa/commit/92a3d2d5d3dfe6698b0bbe51e94b63e598c49b8a))

## [2.3.1](https://github.com/timo-reymann/nginx-spa/compare/2.3.0...2.3.1) (2023-06-14)


### Bug Fixes

* **deps:** update nginx docker tag to v1.25.1 ([#15](https://github.com/timo-reymann/nginx-spa/issues/15)) ([8df083e](https://github.com/timo-reymann/nginx-spa/commit/8df083edb2051d95bde5b245b8fdd54e0e62de3a))

## [2.3.0](https://github.com/timo-reymann/nginx-spa/compare/2.2.5...2.3.0) (2023-05-28)


### Features

* **deps:** update nginx docker tag to v1.25.0 ([#14](https://github.com/timo-reymann/nginx-spa/issues/14)) ([569974d](https://github.com/timo-reymann/nginx-spa/commit/569974dbbab7af6d6b425a1aeac633fd523a353c))

## [2.2.5](https://github.com/timo-reymann/nginx-spa/compare/2.2.4...2.2.5) (2022-12-06)


### Bug Fixes

* Trigger release ([b65da37](https://github.com/timo-reymann/nginx-spa/commit/b65da3725532c0f659de1eeea719c2400c246a5b))

## [2.2.4](https://github.com/timo-reymann/nginx-spa/compare/2.2.3...2.2.4) (2022-12-06)


### Bug Fixes

* Fix dependency for tag ([0ed511b](https://github.com/timo-reymann/nginx-spa/commit/0ed511bcb37bf3cee262230286870859210aea22))

## [2.2.3](https://github.com/timo-reymann/nginx-spa/compare/2.2.2...2.2.3) (2022-12-06)


### Bug Fixes

* Fix id for step ([7cfee3d](https://github.com/timo-reymann/nginx-spa/commit/7cfee3d14da25b22a7a1dfafd58a458b04d41057))

## [2.2.2](https://github.com/timo-reymann/nginx-spa/compare/2.2.1...2.2.2) (2022-12-06)


### Bug Fixes

* Fix conditional for build ([192453f](https://github.com/timo-reymann/nginx-spa/commit/192453f038d8a4b418c953150cf95820bc51309c))

## [2.2.1](https://github.com/timo-reymann/nginx-spa/compare/2.2.0...2.2.1) (2022-12-06)


### Bug Fixes

* Trigger release ([b8d9cf1](https://github.com/timo-reymann/nginx-spa/commit/b8d9cf1403e95d5581e1bddc77360791a99fd0df))

## [2.2.0](https://github.com/timo-reymann/nginx-spa/compare/2.1.2...2.2.0) (2022-12-06)


### Features

* Trigger release ([e61fbda](https://github.com/timo-reymann/nginx-spa/commit/e61fbdada0181636f458fbf67f1620813006a2b9))
