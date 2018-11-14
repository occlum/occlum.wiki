# Encrypted File System

This is the design of an encrypted file system based on SGX Protected File System Library (sgx_tprotected_fs).

## Security goals

Security objectives
  * The confidentiality and integrity of file data
  * The confidentiality and integrity of some file metadata (e.g., names, types, permissions, owners, etc.)

Security non-objectives
  * The freshness of the file system (rollback attacks)
  * The availability of the file system (denial-of-service attacks)
  * The access patterns of the file system (information-inference attacks)
  * The sizes of the file system (side-channel attacks)
  * The correct timestamps of the file system (system-clock attacks)

To be updated...
