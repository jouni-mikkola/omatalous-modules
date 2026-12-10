# omatalous-modules

Release assets of the Omatalous add-on module. Each release holds an encrypted bundle (`module-<version>.tar.gz.enc`),
its signature and a key file that lists, per household, the version key wrapped to that household's public key.

Only ciphertext is published here. A household that the maintainer has approved opens it with its own private key,
which never leaves its install. There is no source in this repository.
