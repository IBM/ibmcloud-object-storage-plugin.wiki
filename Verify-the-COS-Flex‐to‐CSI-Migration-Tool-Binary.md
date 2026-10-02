# Verify the COS Flex-to-CSI Migration Tool Binary

This guide describes how to verify the authenticity and integrity of the `cos-flex-to-csi` migration tool binary using a cryptographic signature. Verification confirms that the binary has not been tampered with and was produced by the expected source.

Two methods are supported: **cosign** and **openssl**. Both methods require the public key (`migration-tool.pub`) and the `.cosign.sig` signature file that are distributed alongside each release binary.

---

## Prerequisites

Download the following release assets before proceeding:

| Asset | Description |
|---|---|
| `cos-flex-to-csi-<version>-<platform>.tar.gz` | The migration tool binary archive |
| `cos-flex-to-csi-<version>-<platform>.tar.gz.cosign.sig` | Cosign signature file for the archive |
| `migration-tool.pub` | Public key used to verify the signature |

> Replace `<version>` and `<platform>` with the actual release version and your target platform (e.g., `v1.0.0-darwin`, `v1.0.0-linux`).

---

## Method 1: Verify Using cosign

### Prerequisite

Install [`cosign`](https://docs.sigstore.dev/cosign/system_config/installation/) on your system before proceeding.

Verify the installation:
```bash
cosign version
```

### Command

```bash
cosign verify-blob \
  --key <path_to_public_key> \
  --signature <path_to_signature_file> \
  <path_to_binary_archive> \
  --insecure-ignore-tlog=true
```

| Placeholder | Description |
|---|---|
| `<path_to_public_key>` | Path to the `migration-tool.pub` public key file |
| `<path_to_signature_file>` | Path to the `.cosign.sig` signature file |
| `<path_to_binary_archive>` | Path to the `.tar.gz` binary archive to verify |

### Example

```bash
cosign verify-blob \
  --key migration-tool.pub \
  --signature cos-flex-to-csi-v1.0.0-darwin.tar.gz.cosign.sig \
  cos-flex-to-csi-v1.0.0-darwin.tar.gz \
  --insecure-ignore-tlog=true
```

### Expected Output

```
Verified OK
```

A `Verified OK` message confirms the binary is authentic and has not been modified since it was signed.

---

## Method 2: Verify Using openssl

### Prerequisite

Install [`openssl`](https://www.openssl.org/) on your system before proceeding.

Verify the installation:
```bash
openssl version
```

### Step 1 — Decode the Base64-encoded signature

The `.cosign.sig` file is Base64-encoded. Decode it first to produce a raw binary signature file:

```bash
openssl enc -d -A -base64 \
  -in <path_to_signature_file> \
  -out <decoded_signature_output_file>
```

| Placeholder | Description |
|---|---|
| `<path_to_signature_file>` | Path to the `.cosign.sig` file |
| `<decoded_signature_output_file>` | Output filename for the decoded signature (e.g., appending `.decoded` to the original filename is recommended for clarity) |

### Step 2 — Verify the signature against the binary

```bash
openssl dgst -sha256 -verify <path_to_public_key> \
  -signature <decoded_signature_output_file> \
  -binary <path_to_binary_archive>
```

| Placeholder | Description |
|---|---|
| `<path_to_public_key>` | Path to the `migration-tool.pub` public key file |
| `<decoded_signature_output_file>` | Path to the decoded signature file produced in Step 1 |
| `<path_to_binary_archive>` | Path to the `.tar.gz` binary archive to verify |

### Example

```bash
# Step 1: Decode the signature
openssl enc -d -A -base64 \
  -in cos-flex-to-csi-v1.0.0-linux.tar.gz.cosign.sig \
  -out cos-flex-to-csi-v1.0.0-linux.tar.gz.cosign.sig.decoded

# Step 2: Verify the binary
openssl dgst -sha256 -verify migration-tool.pub \
  -signature cos-flex-to-csi-v1.0.0-darwin.tar.gz.cosign.sig.decoded \
  -binary cos-flex-to-csi-v1.0.0-darwin.tar.gz
```

### Expected Output

```
Verified OK
```

Any output other than `Verified OK` — such as `Verification Failure` — indicates the binary has been modified or the wrong key or signature file was used. **Do not use a binary that fails verification.**

---

## Troubleshooting

| Symptom | Possible Cause | Resolution |
|---|---|---|
| `Error: no such file or directory` | Wrong path to key, signature, or binary | Double-check all file paths and ensure assets are in the current directory |
| `Verification Failure` | Binary, signature, or key mismatch | Ensure all three assets are from the same release and platform |
| `cosign: command not found` | cosign is not installed | Follow the [cosign installation guide](https://docs.sigstore.dev/cosign/system_config/installation/) |
| `openssl: command not found` | openssl is not installed | Install openssl via your system package manager (e.g., `brew install openssl` on macOS, `apt install openssl` on Debian/Ubuntu) |
