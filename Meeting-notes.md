# Meeting notes

## 2021-07-27

*  **How to do meeting notes?**: We're using the GitHub wiki. But it turns out that these pages do not make it into the main git repository. This is in contrast to GitHub Pages, which use a branch in the main repository.
*  **How to do design docs?**: Let's use a docs/ subdirectory with a Pull Request.
*  l9i has ideas about a new version of the URL. We need some kind of checksumming of the message, also to sanity-check the encoding of the message. We have `prefixN` in the protocol. l9i has a XOR-based proposal based on a hash of the message to XOR into the public key. We could also use HMAC with the public key as the key part.
*  markusrudy would like to see an init/update/finialize API for glome.c.