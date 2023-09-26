# B.1 Core Jets Support

## B.1.1 Jets for multi-bit logic

**TODO**: define bit<sub>n,m</sub>: 2<sup>n</sup> → 2


* :no_entry_sign:  - N/A or Not Needed
* :white_circle: - In Progress
* :heavy_check_mark: - Done

| Jet | 1-bit (2<sup>1</sup>) | 2-bit (2<sup>2</sup>) | 4-bit (2<sup>4</sup>) | 8-bit (2<sup>8</sup>) | 16-bit (2<sup>16</sup>) | 32-bit (2<sup>32</sup>) | 64-bit (2<sup>64</sup>) | 128-bit (2<sup>128</sup>) | 256-bit (2<sup>256</sup>) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| verify | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| low | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| high | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| complement | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| and| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| or | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| xor | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| maj | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| xor3 | :no_entry_sign: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| ch | :no_entry_sign:  | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| some | :no_entry_sign:  | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| all | :no_entry_sign:  | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| eq | :no_entry_sign:  | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |   |   |   |
| full-left-shift | :white_circle: |  |   |   |   |  |   |   |   |
| full-right-shift | :white_circle: |  |   |   |   |  |   |   |   |
| leftmost | :white_circle: |  |   |   |   |  |   |   |   |
| rightmost | :white_circle: |  |   |   |   |  |   |   |   |
| left-pad-low | :white_circle: |  |   |   |   |  |   |   |   |
| left-pad-high | :white_circle: |  |   |   |   |  |   |   |   |
| left-extend |  |  |   |   |   |  |   |   |   |
| right-pad-low |  |  |   |   |   |  |   |   |   |
| right-pad-high |  |  |   |   |   |  |   |   |   |
| right-extend |  |  |   |   |   |  |   |   |   |
| right-shift-with |  |  |   |   |   |  |   |   |   |
| right-shift |  |  |   |   |   |  |   |   |   |
| right-rotate |  |  |   |   |   |  |   |   |   |
| transpose |  |  |   |   |   |  |   |   |   |
| find-first-high |  |  |   |   |   |  |   |   |   |
| find-last-high |  |  |   |   |   |  |   |   |   |
| bit |  |  |   |   |   |  |   |   |   |

## B.1.2 Jets for arithmetic

| Jet | 1-bit (2<sup>1</sup>) | 2-bit (2<sup>2</sup>) | 4-bit (2<sup>4</sup>) | 8-bit (2<sup>8</sup>) | 16-bit (2<sup>16</sup>) | 32-bit (2<sup>32</sup>) | 64-bit (2<sup>64</sup>) | 128-bit (2<sup>128</sup>) | 256-bit (2<sup>256</sup>) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| one |  |  |   |   |   |  |   |   |   |
| full-add |  |  |   |   |   |  |   |   |   |
| add |  |  |   |   |   |  |   |   |   |
| full-increment |  |  |   |   |   |  |   |   |   |
| increment |  |  |   |   |   |  |   |   |   |
| popcount |  |  |   |   |   |  |   |   |   |
| full-subtract |  |  |   |   |   |  |   |   |   |
| subtract |  |  |   |   |   |  |   |   |   |
| negate |  |  |   |   |   |  |   |   |   |
| full-decrement|  |  |   |   |   |  |   |   |   |
| decrement |  |  |   |   |   |  |   |   |   |
| full-multiply |  |  |   |   |   |  |   |   |   |
| multiply |  |  |   |   |   |  |   |   |   |
| is-zero |  |  |   |   |   |  |   |   |   |
| is-one |  |  |   |   |   |  |   |   |   |
| le (unsigned) |  |  |   |   |   |  |   |   |   |
| lt (unsigned) |  |  |   |   |   |  |   |   |   |
| min (unsigned) |  |  |   |   |   |  |   |   |   |
| max (unsigned) |  |  |   |   |   |  |   |   |   |
| median (unsigned) |  |  |   |   |   |  |   |   |   |
| div2n1n |  |  |   |   |   |  |   |   |   |
| div-mod (unsigned) |  |  |   |   |   |  |   |   |   |
| divide (unsigned) |  |  |   |   |   |  |   |   |   |
| modulo (unsigned) |  |  |   |   |   |  |   |   |   |
| divides (unsigned) |  |  |   |   |   |  |   |   |   |
| eea (unsigned) |  |  |   |   |   |  |   |   |   |
| bezout (unsigned) |  |  |   |   |   |  |   |   |   |
| gcd (unsigned) |  |  |   |   |   |  |   |   |   |
| cofactors (unsigned) |  |  |   |   |   |  |   |   |   |
| lcm (unsigned) |  |  |   |   |   |  |   |   |   |
| jacobi (unsigned) |  |  |   |   |   |  |   |   |   |
| absolute-value (signed input/unsigned output) |  |  |   |   |   |  |   |   |   |
| sign |  |  |   |   |   |  |   |   |   |
| signed-le |  |  |   |   |   |  |   |   |   |
| signed-lt |  |  |   |   |   |  |   |   |   |
| signed-min |  |  |   |   |   |  |   |   |   |
| signed-max |  |  |   |   |   |  |   |   |   |
| signed-median |  |  |   |   |   |  |   |   |   |
| signed-right-shift |  |  |   |   |   |  |   |   |   |
| signed-divmod (unsigned denominator) |  |  |   |   |   |  |   |   |   |
| signed-div (unsigned denominator) |  |  |   |   |   |  |   |   |   |
| signed-signed-divmod (signed denominator) |  |  |   |   |   |  |   |   |   |
| signed-signed-div (signed denominator) |  |  |   |   |   |  |   |   |   |

## B.1.3 Jets for hash functions

### B.1.3.1 Jets for SHA-2

* Ctx8 := (2<sup>8</sup>)<sup><64</sup> × (2<sup>64</sup> × 2<sup><256</sup>)

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| sha-256-block | 2<sup>256</sup> × 2<sup>212</sup> | 2<sup>256</sup> | Yes |
| sha-256-iv | 1 | 2<sup>256</sup> | Yes |
| sha-256-ctx-8-add | Ctx8 × (2<sup>8</sup>)<sup>2<sup>n</sup></sup> | Ctx8 | Yes |
| sha-256-ctx-8-add-buffer-511 | Ctx8 × (2<sup>8</sup>)<sup><512</sup> | Ctx8 | Yes |
| sha-256-ctx-8-finalize | Ctx8 | 2<sup>256</sup> | Yes |
| sha-256-ctx-8-init | 1 | Ctx8 | Yes |

### B.1.3.2 Jets for SHA-3

* X<sup>5</sup> := X × X<sup>4</sup>
* X<sup>1600</sup> := ((X<sup>64</sup>)<sup>5</sup>)<sup>5</sup>

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| sha3-zero | 1 | 2<sup>1600</sup> | Yes |
| sha3-absorb | 2<sup>64</sup> × 2<sup>1600</sup> | 2<sup>1600</sup> | Yes |
| sha3-xor | 2<sup>1600</sup> × 2<sup>1600</sup> | 2<sup>1600</sup> | Yes |
| sha3-permute | 2<sup>1600</sup> | 2<sup>1600</sup> | Yes |
| sha3-squeeze-256 | 2<sup>1600</sup> | 2<sup>256</sup> | Yes |
| sha3-squeeze-512 | 2<sup>1600</sup> | 2<sup>512</sup> | Yes |

### B.1.3.3 Jets for RIPEMD

### B.1.3.4 Jets for SHA-1 (RESERVED)

### B.1.4 Jets for elliptic curve functions

### B.1.4.1 Jets for secp256k1

**TODO**: Verify that all equivalent FE and Scalar inputs yield equal outputs.

* Scalar := 2<sup>256</sup>, 2<sup>129</sup> := 2 × 2<sup>128</sup>
* Finite Field Element (FE) := 2<sup>256</sup>
* Group Element (GE) := FE × FE
* Group Element Jacobian := GE × FE
* Point := 2 × FE

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| secp256k1-point-verify | ((Scalar × Point)<sup>2n</sup> × Scalar) × Point | 1 | TODO8? |
| secp256k1-decompress | Point | S(GE) | Yes |
| secp256k1-linear-verify | ((Scalar × GE)<sup>2n</sup> × Scalar) × GE | 1 | TODO8? |
| secp256k1-linear-combination | (Scalar × GEJ)<sup>2n</sup> × Scalar | GEJ | TODO8? |
| secp256k1-scale  | GEJ | GEJ | Yes |
| secp256k1-generate | Scalar | GEJ | Yes |
| secp256k1-gej-infinity | 1 | GEJ | Yes |
| secp256k1-gej-normalize | GEJ | S(GE) | Yes |
| secp256k1-gej-negate | GEJ | GEJ | Yes |
| secp256k1-ge-negate | GE | GE | Yes |
| secp256k1-gej-double | GEJ | GEJ | Yes |
| secp256k1-gej-add | GEJ × GEJ | GEJ | Yes |
| secp256k1-gej-ge-add-ex | GEJ × GEJ | FE × GEJ| Yes |
| secp256k1-gej-ge-add | GEJ × GE | GEJ | Yes |
| secp256k1-gej-rescale | GEJ × FE | GEJ | Yes |
| secp256k1-gej-is-infinity | GEJ | 2 | Yes |
| secp256k1-gej-equiv | GEJ × GEJ | 2 | Yes / Does not exist in libsecp256k1 |
| secp256k1-gej-ge-equiv | GEJ × GE | 2 | Yes / Does not exist in libsecp256k1 |
| secp256k1-gej-x-equiv | FE × GEJ | 2 | Yes |
| secp256k1-gej-y-is-odd | GEJ | 2 | Yes |
| secp256k1-gej-is-on-curve | GEJ | 2 | Yes |
| secp256k1-ge-is-on-curve | GEJ | 2 | Yes |
| secp256k1-scalar-normalize | Scalar | Scalar | Yes |
| secp256k1-scalar-negate | Scalar | Scalar | Yes |
| secp256k1-scalar-add | Scalar × Scalar | Scalar | Yes |
| secp256k1-scalar-square | Scalar | Scalar | Yes |
| secp256k1-scalar-multiply | Scalar × Scalar | Scalar | Yes |
| secp256k1-scalar-multiply-lambda | Scalar | Scalar | Yes |
| secp256k1-scalar-invert | Scalar | Scalar | Yes |
| secp256k1-scalar-is-zero | Scalar | 2 | Yes |
| secp256k1-ge-scale-lambda | GE | GE | Yes |
| secp256k1-gej-scale-lambda | GEJ | GEJ | Yes / Consider removing |
| secp256k1-scalar-split-lambda |  | 2<sup>129</sup> × 2<sup>129</sup> | Yes / TODO Properties |
| secp256k1-short-scalar | 2<sup>129</sup> | Scalar | Yes |
| secp256k1-fe-normalize | FE | FE | Yes |
| secp256k1-fe-negate | FE | FE | Yes |
| secp256k1-fe-add | FE × FE | FE | Yes |
| secp256k1-fe-square | FE | FE | Yes |
| secp256k1-fe-multiply | FE × FE | FE | Yes |
| secp256k1-fe-multiply-beta | FE | FE | Yes |
| secp256k1-fe-invert | FE | FE | Yes |
| secp256k1-fe-square-root | FE | S(FE) | Yes |
| secp256k1-fe-is-zero | FE | 2 | Yes |
| secp256k1-fe-is-odd | FE | 2 | Yes |
| secp256k1-fe-is-quad | FE | 2 | Yes |


## B.1.5 Jets for digital signatures
### B.1.5.1 Jets for secp256k1 based digital signatures

* Pubkey := 2<sup>256</sup>
* Signature := 2<sup>512</sup>

| Jet | Inputs / Arguments | Outputs / Returns | Can Fail | Supported |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| bip0340-schnorr-verify |(Pubkey × 2<sup>256</sup>) × Signature | 1 | Yes  | Yes |
| bip0340-challenge-iv | 1 | 2<sup>256</sup> | No  | Yes |
| bip0340-challenge-midstate | FE x Pubkey | 2<sup>256</sup> | No  | Yes |
| secp256k1-signature-unpack | Signature | S(FE × Scalar) | No  | Yes |
| secp256k1-Pubkey-unpack | Pubkey | S(GE) | No  | Yes |
| ssecp256k1-Pubkey-unpack-neg | Pubkey | S(GE) | No  | Yes |
| secp256k1-ecdsa | No Info? | No Info? | No  | Yes |


## B.1.6 Jets for Simplicity
### B.1.6.1 Jets for tagged hash IVs

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| iden-commitment-tag |  |  | Yes |
| comp-commitment-tag |  |  | Yes |
| unit-commitment-tag |  |  | Yes |
| iden-commitment-tag |  |  | Yes |
| injl-commitment-tag |  |  | Yes |
| injr-commitment-tag |  |  | Yes |
| case-commitment-tag |  |  | Yes |
| pair-commitment-tag |  |  | Yes |
| take-commitment-tag |  |  | Yes |
| drop-commitment-tag |  |  | Yes |
| witness-commitment-tag |  |  | Yes |
| disconnect-commitment-tag |  |  | Yes |
| fail-commitment-tag |  |  | Yes |
| signature-tag | 1 | 2<sup>256</sup> | Yes |
| sighash-tag |  |  | Yes |


## B.1.7 Jets for Bitcoin (without primitives)

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| parse-lock | 2<sup>32</sup> | 2<sup>32</sup> + 2<sup>32</sup> | Yes |
| parse-sequence | 2<sup>32</sup> | S(2<sup>16</sup> + 2<sup>16</sup>) | Yes |


# B.2 Bitcoin Jets
## B.2.1 Signature Hash Modes

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| sighash-all | 1 | 2<sup>256</sup> | Yes |
| sighash-single | 1 | 2<sup>256</sup> (anyone can pay) | Yes |
| sighash-outputs | Index × 2<sup>32</sup> | 2<sup>32</sup> (anyone can pay) | Yes |


## B.2.2 Time Locks

* Height := 2<sup>32</sup>
* Time := 2<sup>32</sup>
* Distance := 2<sup>16</sup>
* Duration := 2<sup>16</sup>

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| check-lock-height | Height | 1 | Yes |
| check-lock-time | Time | 1 | Yes |
| check-lock-distance | Distance | 1 | Yes |
| check-lock-duration | Duration | 1 | Yes |
| tx-height-lock | 1 | Height | Yes |
| tx-time-lock | 1 | Time | Yes |
| tx-distance-lock | 1 | Distance | Yes |
| tx-duration-lock | 1 | Duration | Yes |
| is-final | Height | 1 | Yes |


## B.2.3 Transaction

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| script-cmr | 1 | 2<sup>256</sup> | Yes |
| internal-key | 1 | Pubkey | Yes |
| current-index | 1 | 2<sup>32</sup> | Yes |
| num-inputs | 1 | 2<sup>32</sup> | Yes |
| num-outputs | 1 | 2<sup>32</sup> | Yes |
| lock-time | 1 | Lock | Yes |
| fee | 1 | 2<sup>64</sup> | Yes |
| output-value | 2<sup>32</sup> | S(2<sup>64</sup>) | Yes |
| output-script-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| total-output-value | 1 | 2<sup>64</sup> | Yes |
| current-prev-outpoint | 1 | Outpoint | Yes |
| current-value | 1 | 2<sup>64</sup> | Yes |
| current-script-hash | 1 | 2<sup>256</sup> | Yes |
| current-sequence | 1 | 2<sup>32</sup> | Yes |
| current-annex-hash | 1 | S(2<sup>256</sup>) | Yes |
| current-script-sig-hash | 1 | 2<sup>256</sup> | Yes |
| input-prev-outpoint | 2<sup>32</sup> | S(Outpoint) | Yes |
| input-value | 2<sup>32</sup> | S(2<sup>64</sup>) | Yes |
| input-script-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| input-sequence | 2<sup>32</sup> | S(2<sup>32</sup>) | Yes |
| input-annex-hash | 2<sup>32</sup> | S(S(2<sup>256</sup>)) | Yes |
| input-script-sig-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| total-input-value | 1 | 2<sup>64</sup> | Yes |
| tapleaf-version | 1 | 2<sup>8</sup> | Yes |
| tapbranch | 2<sup>8</sup> | S(2<sup>256</sup>) | Yes |
| version | 1 | 2<sup>32</sup> | Yes |


# B.3 Elements Jets
## B.3.1 Signature Hash Modes xxx

* Ctx8:= (2<sup>8</sup>)<sup><64</sup> × (2<sup>64</sup> × 2<sup><256</sup>)

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| sig-all-hash | 1 | 2<sup>256</sup> | TODO? |
| sighash-single | 1 | 2<sup>256</sup> (anyone can pay) | TODO? |
| sighash-outputs | Index × 2<sup>32</sup> | 2<sup>32</sup> (anyone can pay) | TODO? |
| tx-hash | 1 | 2<sup>256</sup> | Yes |
| tap-env-hash | 1 | 2<sup>256</sup> | Yes |
| inputs-hash | 1 | 2<sup>256</sup> | Yes |
| outputs-hash | 1 | 2<sup>256</sup> | Yes |
| issuances-hash | 1 | 2<sup>256</sup> | Yes |
| input-UTXOs-hash | 1 | 2<sup>256</sup> | Yes |
| output-asset-amounts-hash | 1 | 2<sup>256</sup> | Yes |
| output-scripts-hash | 1 | 2<sup>256</sup> | Yes |
| output-nonces-hash | 1 | 2<sup>256</sup> | Yes |
| output-range-proofs-hash | 1 | 2<sup>256</sup> | Yes |
| output-surjection-proofs-hash | 1 | 2<sup>256</sup> | Yes |
| input-outpoints-hash | 1 | 2<sup>256</sup> | Yes |
| input-sequences-hash | 1 | 2<sup>256</sup> | Yes |
| input-annexes-hash | 1 | 2<sup>256</sup> | Yes |
| input-script-sigs-hash | 1 | 2<sup>256</sup> | Yes |
| issuance-asset-amounts-hash | 1 | 2<sup>256</sup> | Yes |
| issuance-token-amounts-hash | 1 | 2<sup>256</sup> | Yes |
| issuance-range-proofs-hash | 1 | 2<sup>256</sup> | Yes |
| issuance-blinding-entropy-hash | 1 | 2<sup>256</sup> | Yes |
| input-asset-amounts-hash | 1 | 2<sup>256</sup> | Yes |
| input-scripts-hash | 1 | 2<sup>256</sup> | Yes |
| tap-leaf-hash | 1 | 2<sup>256</sup> | Yes |
| tapbranch-hash | 1 | 2<sup>256</sup> | Yes |
| outpoint-hash | Ctx8 × (S(2<sup>256</sup>) × Outpoint) | Ctx8 | Yes |
| asset-amount-hash | Ctx8 × (Asset(1) × Asset(1)) | Ctx8 | Yes |
| nonce-hash | Ctx8 × (S(Nonce)) | Ctx8 | Yes |
| annex-hash | Ctx8 × (S(2<sup>256</sup>)) | Ctx8 | Yes |
| build-tapleaf-simplicity | 2<sup>256</sup> | 2<sup>256</sup> | Yes |
| build-tapbranch | 2<sup>256</sup> | 2<sup>256</sup> | Yes |


## B.3.2 Time Locks

* Height := 2<sup>32</sup>
* Time := 2<sup>32</sup>
* Distance := 2<sup>16</sup>
* Duration := 2<sup>16</sup>

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| check-lock-height | Height | 1 | Yes |
| check-lock-time | Time | 1 | Yes |
| check-lock-distance | Distance | 1 | Yes |
| check-lock-duration | Duration | 1 | Yes |
| tx-lock-height | 1 | Height | Yes |
| tx-lock-time | 1 | Time | Yes |
| tx-lock-distance | 1 | Distance | Yes |
| tx-lock-duration | 1 | Duration | Yes |
| tx-is-final | Height | 1 | 2 |


## B.3.3 Issuance

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| issuance | Index | S(S(2)) | Yes |
| issuance-asset | Index | S(S(ExplicitAsset)) | Yes |
| issuance-token | Index | S(S(ExplicitAsset)) | Yes |
| issuance-entropy | Index | S(S(2<sup>256</sup>)) | Yes |
| calculate-issuance-entropy | Outpoint × 2<sup>256</sup> | 2<sup>256</sup> | Yes |
| calculate-asset | 2<sup>256</sup> | ExplicitAsset | Yes |
| calculate-explicit-token | 2<sup>256</sup> | ExplicitAsset | Yes |
| calculate-confidential-token | 2<sup>256</sup> | ExplicitAsset | Yes |


## B.3.4 Transaction

| Jet | Inputs / Arguments | Outputs / Returns | Supported |
| ------------- | ------------- | ------------- | ------------- |
| outputIsFee | Index | S(2) | Yes |
| script-cmr | 1| 2<sup>256</sup> | Yes |
| internal-key | 1 | Pubkey | Yes |
| current-index | 1| 2<sup>32</sup> | Yes |
| num-inputs | 1 | 2<sup>32</sup> | Yes |
| num-outputs | 1 | 2<sup>32</sup> | Yes |
| lock-time | 1 | Lock | Yes |
| output-asset | 2<sup>32</sup> | S(Asset(1)) | Yes |
| output-amount | 2<sup>32</sup> | S(Asset(1) × Asset(1)) | Yes |
| output-nonce | 2<sup>32</sup>| S(2) | S(S(Nonce)) |
| output-script-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| output-null-datum | 2<sup>32</sup> × 2<sup>32</sup> | S(S(2<sup>2</sup> × 2<sup>256</sup> + (2 + 2<sup>4</sup>))) | Yes |
| output-surjection-proof| 2<sup>32</sup> | 2<sup>256</sup> | Yes |
| output-range-proof | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| total-fee | Index | ExplicitAsset | ExplicitAsset |
| current-pegin | 1 | S(2) | S(2<sup>256</sup>) |
| current-prev-outpoint | 1 | Outpoint | Yes |
| current-asset | 1 | Asset(1) | Yes |
| current-amount | 1 | Asset(1) × Amount(1) | Yes |
| current-script-hash | 1 | 2<sup>256</sup> | Yes |
| current-sequence | 1 | 2<sup>32</sup> | Yes |
| current-annex-hash | 1 | S(2<sup>256</sup>) | Yes |
| current-script-sig-hash | 1 | 2<sup>256</sup> | Yes |
| current-reissuance-blinding | 1 | S(ExplicitNonce) | Yes |
| current-new-issuance-contract | 1 | S(2<sup>256</sup>) | Yes |
| current-reissuance-entropy | 1 | S(2<sup>256</sup>) | Yes |
| current-issuance-asset-amount | 1 | S(Amount(1)) | Yes |
| current-issuance-token-amount | 1 | S(TokenAmount(1)) | Yes |
| current-issuance-asset-proof | 1 | 2<sup>256</sup> | Yes |
| current-issuance-token-proof | 1| 2<sup>256</sup> | Yes |
| input-pegin | 2<sup>32</sup> | S(S(2<sup>256</sup>)) | Yes |
| input-prev-outpoint | 2<sup>32</sup> | S(Output) | Yes |
| input-asset | 2<sup>32</sup> | S(Asset(1)) | Yes |
| input-amount | 2<sup>32</sup> | S(Asset(1) × Asset(1)) | Yes |
| input-script-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| input-sequence | 2<sup>32</sup> | S(2<sup>32</sup>) | Yes |
| input-annex-hash | 2<sup>32</sup> | S(S(2<sup>256</sup>)) | Yes |
| input-script-sig-hash | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| reissuance-blinding | 2<sup>32</sup> | S(S(ExplicitNonce)) | Yes |
| new-issuance-contract | 2<sup>32</sup> | S(S(2<sup>256</sup>)) | Yes |
| reissuance-entropy | 2<sup>32</sup> | S(S(2<sup>256</sup>)) | Yes |
| issuance-asset-amount | 2<sup>32</sup> | S(S(Amount(1))) | Yes |
| issuance-token-amount | 2<sup>32</sup> | S(S(TokenAmount(1))) | Yes |
| issuance-asset-proof | 2<sup>32</sup> | S(2) | Yes |
| issuance-token-proof | 2<sup>32</sup> | S(2<sup>256</sup>) | Yes |
| tapleaf-version | 1 | 2<sup>8</sup>  | Yes |
| tapbranch | 2<sup>8</sup> | S(2<sup>256</sup>) | Yes |
| version | 1 | 2<sup>32</sup> | Yes |
| genesis-block-hash | 1 | 2<sup>256</sup> | Yes |


Other Jets:
TODO