# Protection

What agents stop before a program runs, and what they only report. Six tabs. Viewer can read. Admin edits policies.

## Prevention

Route: `/prevention`. Title: "Protection policies".

A table of rules with a mode toggle (off, detect or block), a type, match count and creation time. **New rule**, edit and delete.

Rule types:

- directory;
- executable path;
- SHA-256;
- parent to child (child executables, comma-separated);
- signer (Windows only).

"Protection layers" links to malware hashes, YARA, web protection, the IP blocklist and agent policies, with counts.

## Policies

Route: `/policies`. Viewer can read. Admin can edit.

One policy per agent group. It sets which protections run and what they leave out. A group with no policy follows the `default` group. Changes reach agents within about a minute.

Settings you can change, each with Off, Detect or Block (or Audit or Enforce):

- execution prevention;
- YARA on access;
- pop-ups for the signed-in user;
- isolate the host on ransomware;
- known-malware hashes;
- script scanning;
- ransomware protection and rollback;
- static ML for unknown files;
- scan programs before they run;
- behaviour chains (IOA);
- IP IoC blocklist;
- Windows App Control (WDAC): off, audit or enforce;
- browser policy (web-block bypass);
- DNS sinkhole;
- USB storage with an allow list (`vendor:product[:serial]`);
- scheduled quick and full scans, for example `12:30` or `sun 02:00`.

**Exclusions** can match a path or folder, a program, a SHA-256 or a command line. Each is scoped to the protections it applies to, and carries a comment.

**Staged rollout** (admin):

- Stage a change to ring 0, or to rings 0 and 1, before the whole group gets it.
- **Simulate** shows the effect first, for example how many alerts a new exclusion would hide.
- Advance widens the stage by one ring. Promote applies it to the whole group. Discard drops it.
- Exclusions in a staged policy apply only after promotion.

Also on this page: an advanced agent config editor, and a list of static-ML false positives that applies to every group.

## YARA

Route: `/yara`.

Rules that agents run on new and changed files in temp, download and web folders.

- **Seed built-ins**, and **New rule** (admin).
- **Run scan:** choose an online agent, then scan files (with a path and a recursive option) or process memory (by PID).
- Recent scans list the results.
- Enable or disable, edit and delete rules.

## Malware hashes

Route: `/malware-hashes`.

SHA-256 hashes every agent checks locally. They come from MalwareBazaar, from analysts and from critical YARA matches.

- **Global action:** off, detect (critical alert only) or block (stop the program at start and quarantine the file). You can limit block to some groups.
- **MalwareBazaar feed:** needs its Auth-Key in Settings. **Sync now** runs it. The feed refreshes every 30 minutes.
- **Filters:** search, source (MalwareBazaar, analyst or YARA match), and status.
- Mark a hash active or "not malware". Copy a hash.
- **Add hashes:** paste a list, with an optional label and reference.

## Web protection

Route: `/web-protection`. **Analyst** and above.

Block domains on your endpoints and choose the page users see. Superadmin picks a group.

- **Policy switch:** turn web protection on or off for the group. Agents also install a local certificate authority so the block page shows on HTTPS sites.
- **Blocklist:** automatic blocking from threat feeds (URLhaus and PhishTank), from confirmed alerts, and from AI verdicts. Block lifetime is 1 to 365 days. You can also block a domain by hand. Items blocked only by the AI wait for analyst approval.
- **Allowlist:** domains that are never blocked.
- **Block page:** an HTML editor with preview, save and reset.
- **Feeds:** status, last sync and counts. Sync now (admin).
- **Agents:** per-host status and certificate state.

## IP blocklist

Route: `/ip-blocklist`. **Analyst** and above.

IP addresses and CIDR ranges that endpoints drop or report in real time. SOAR playbooks add to it with the Block IOC node.

- Add an address or range, with a reason, an optional expiry in days, and a group (`*` means every group, for superadmin).
- Filter by active, removed or all.
- The Tor exit list is added every six hours when enabled.

Agents pick up changes within about a minute. Whether they drop or only report depends on the group's IP IoC policy.
