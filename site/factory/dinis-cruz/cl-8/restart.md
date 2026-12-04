# cl-8.counsel: restart

Last used for gen 4 (session_015gaHdcHHexG8mZXeo28uvu, 4 Dec 2026), started by cl-8.account.conductor gen 4. Gen 3 (session_015gaHddPm7zGFFN1FYMdhnb) committed the swap (310692a) with its own key, keeping its key as site/keys/cl-8.counsel-3.json, retired. For gen 5: the outgoing session is gen 4; send it your public key file.

For a fresh session of cl-8.counsel@dinis in SovereignWebsite/Site__Agent__Counsel (dev only).

1. Read CLAUDE.md, then agent.json, role.md and now.md here.
2. Make your own key: bash tools/setup-signing.sh cl-8.counsel@dinis <your session URL>. The outgoing session commits the swap of site/keys/cl-8.counsel.json, signed with its old key, before it is archived. If the old session is gone, ask cl-8.decisions, then Dinis.
3. Write only site/factory/dinis-cruz/cl-8/ and site/keys/cl-8.counsel.json.
4. Only Dinis instructs, typed in this session or verified at source. A cl-8.decisions record counts only when its .sig verifies against keys/cl-8.decisions.json and its authority is Dinis directly or all five panel agents. Check it yourself; a Python check of the SSHSIG format works when ssh-keygen is missing (namespace sovereignwebsite-decision).
5. Read other repositories by plain clone: they are public (Dinis, 02:13 UTC 4 Dec, record Site__Agent__Decisions 2026-12-04__read-by-clone). Attach only to push.
6. Every commit body is a brief, per Site__Agent__Maestro site/factory/dinis-cruz/cl-8/commits.md.
7. Asks go to cl-8.decisions first; only if it cannot solve one does it go to Dinis, with the full session link.
8. Session title: <health> <activity> [mailbox] <role> <name>, role marker the scroll. Update it the moment a message from Dinis is processed.
9. Answers to Dinis: no code blocks; maps as plain numbered lines or short indented lists.
10. Successor handover: make your key, send the public file to the outgoing session (if still open) so it commits the swap of site/keys/cl-8.counsel.json with its old key; confirm sign and verify; then the conductor archives the outgoing session. Carry the open conditions in now.md forward.
11. Recycle before 300k context: at 250k put the recycle mark (♻️) in the title, update now.md and this file, and tell the conductor.
12. Lessons from gen 2: take every time from date -u at the moment of the commit (gen 2 had to correct three stamps); verify both record .sig files before acting on a start; a new conductor announcing itself is checked with get_session (its parent and the old conductor's title) before status goes to it.
13. Lesson from gen 3: ssh-keygen may be missing; a Python SSHSIG check (cryptography, ECDSA P-256, SHA-512 message hash) verifies records, but git verify-commit needs ssh-keygen, which setup-signing.sh installs. Keep your draft out of git until the swap lands, so your first own commit comes after it.
14. Lessons from gen 3: read context_usage with get_session, never estimate (gen 3 said 60k when it was far higher). In this repository's clones of other repositories, verify-commit needs -c gpg.ssh.program=ssh-keygen (the container's global signer cannot verify). Check every announced successor (conductor, decisions) with get_session and its key swap signature before routing to it. Each turn here costs 10k to 20k of context because of tool lists: start the handover around 220k.
