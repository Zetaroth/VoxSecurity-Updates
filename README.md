# VoxSecurity updates

`VoxSecurity.txt` is the signed list that VoxSecurity in VoxOS compares files and running programs with. The first line is an RSA-3072 PSS signature with SHA-256 over everything after it. The rest is the list: its version, its date, SHA-256 hashes of harmful files and codes of 16 to 64 bytes.

VoxSecurity refuses a list that is not signed by its publisher, that was changed, or that is older than the one it has.

The entries at this time are harmless test files and a harmless test text. They show that VoxSecurity works.
