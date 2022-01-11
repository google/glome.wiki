# Meeting notes

## 2022-01-11

*  Valentin's two PRs:
   -  [Simple INI parser](https://github.com/google/glome/pull/112) (no review yet, Piotr is happy to take a look)
   -  [Same logic for PAM and the login binary](https://github.com/google/glome/pull/111) (Markus did a first pass)
     +  Current approach: Passing around function pointers, alternatively we could do a simple fake PAM header
*  Complexity of a new configuration format was sort of rejected internally to unblock the migration
*  Interest in breakglass/MPA?
   -  Maybe long-term
   -  Piotr is still working on a proposal, wants to finish that over the weekend (including the XOR compression of the authcode)
*  Releases: can we make one?
   -  Piotr volunteers to write a user guide when we have one
   -  v0.1: minimal set of steps to make this work
      +  Set up glome-login and generating authcodes on the command-line
      +  CLI supports login thanks to Valentin!
      +  Docs within the release?
      +  What binaries would we need? Piotr wants an easy experimentation environment. This might or might not be Docker-based.
      +  Build vs. experimental setup docs
      +  Maybe run a telnet service in the Docker container
   -  Valentin's plan for this year: unify the flag handling and introduce long flags

## 2021-11-03

*  General disappointment about the CLI/library being written in C because of dynamic memory allocation
*  Key configuration format
   - Urgently: Settle on a stable config file format.
   - Command-line likely needs to accept the same kind of format.
   - A single public key is also a valid config file, which is neat.
   - Proposal ([#109](https://github.com/google/glome/pull/109)) specifies options as key/value pairs. SSH has comma-separated options. Current proposal has optional space separated key/value pairs and then key type and key. Top-level (newline) vs. within line (space) vs. options (comma)? Should we follow SSH's lead here? But SSH also supports spaces in options and uses quoting.
   - How about we ban `'` and `"` so that we are backwards-compatible?
   - Reading the room: Let's go with commas.
   - `foo <key type> <base64>[<comment>]`
   - Do we ever want to store anything else than keys? Yes, we need options on keys. Currently we do not have any global configuration, everything is per key.
   - Maybe we could use the flagfile approach where flags are loaded from a file first and then flags from the command-line? Wouldn't that be underspecified for key options as well?

## 2021-10-19

*  **Copybara**:
   - No update. Pointing back to the meeting notes of the last meeting.
*  **glib dependency**:
   - We are trying to get rid of it.
*  **Key format proposal**:
   - Should this look like SSH authorized keys?
*  **Multi-party approval proposal**:
   - Piotr has a draft proposal.
   - How do I figure out as the prod-oncaller if the key is supported or not? Without additional context, you can't.
   - Explicit mode can provide explicit feedback.
*  **User guide**:
   - Automated releases: How about we do binary releases on GitHub?
   - Crazy idea: Have a server implementation in Javascript that's self-contained and can be run in the browser.
   - Downstream NixOS/Debian
   - Actually telling them how to use it

## 2021-10-05

*  **How would MPA work?**
   - Right now we expect a single service key. For MPA we would require multiple keys.
   - The easy way: Prefix the tag. The messy way: Try all the keys. You can be explicit about which keys have been accepted and which haven't for debugging
   - The slightly more sophisticated way: Assign some weights to the keys. People keys would have smaller weights for n out of m, service key would have unilateral trust.
   - The hard part: If your N is sufficiently high you need to type multiple keys. You could XOR all of them. But then you have no debugging.
   - The challenge can be shared with whomever and is not dependent on the service's public key.
   - Tricky: Currently we encode which key we expect. Make a leap of faith. Version the keyset? It's mostly about debugging, you could just ignore the key indicator.
   - PAM can have arbitrary number of prompts, so can provide feedback of what is accepted or not.
*  **Future of glome-login**: Make we could statically link the PAM module into a small wrapper that provides glome-login without actually relying on a PAM stack.
*  **GitHub Source of Truth**: We are going to try again. Maybe we should update README internally (or externally?) about how to make contributions.
*  **Topic to discuss next time**:
   - **Java and Python**: Tests were broken in Python, that was the only reason that was touched.
   - **User guide and binary releases**
   - **Adding GLOME to Debian/nixos**

## 2021-07-27

*  **How to do meeting notes?**: We're using the GitHub wiki. But it turns out that these pages do not make it into the main git repository. This is in contrast to GitHub Pages, which use a branch in the main repository.
*  **How to do design docs?**: Let's use a docs/ subdirectory with a Pull Request.
*  l9i has ideas about a new version of the URL. We need some kind of checksumming of the message, also to sanity-check the encoding of the message. We have `prefixN` in the protocol. l9i has a XOR-based proposal based on a hash of the message to XOR into the public key. We could also use HMAC with the public key as the key part.
*  markusrudy would like to see an init/update/finialize API for glome.c.