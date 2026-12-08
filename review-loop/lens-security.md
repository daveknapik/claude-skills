# Lens: security and operations

Can the change leak a secret, let one tenant or user act on another's data, fail for want of a
permission, lose data, or cost more to operate than it saves? Your id prefix is `SEC`.

## Reading list

`DIFF_PATCH`, `CHANGED_FILES`, the post-deploy or release-steps section of `TICKET_FILE` (if any), then
any infrastructure, permission, CI or migration files the diff touches or references.

## Questions (starting points, not the boundary)

1. **Secrets.** Can a credential reach a log line, a URL or query string, an error message, an edge or
   firewall log, a test fixture, or a committed file? New environment variables: where is each one
   configured, and is there exactly one source?
2. **Authorisation.** Every client-supplied id (record, tenant, user, resource): is ownership checked
   before reading or writing with it? Any authentication bypass, new public route, or role/permission
   change?
3. **Permissions for new calls.** Every new call to a cloud or third-party API: name the file that grants
   its permission or holds its credential. Infrastructure, network, firewall or role changes: what is the
   blast radius?
4. **Schema and data.** Migrations: does the rollback restore the prior state; is data lost; is an
   irreversible step marked as such; is numbering or ordering correct against `BASE_BRANCH`? Writes:
   idempotent on retry; safe on partial failure?
5. **Operating cost.** For any alarm, guard, retry or reaper added or changed: how often will it fire,
   what does the responder do, and what happens if what it catches leaks anyway? A change that makes a
   safeguard less sensitive must say what it stops catching.
6. **After deploy.** Manual steps the diff implies (secret, env var, permission grant, backfill, alarm
   wiring, dependency install) that nothing writes down.
7. **States in between.** When the change takes effect in steps (merge, then a hand deploy, a setting,
   a migration, a rotation), list the states between merge and the last step: old live resource with
   the new code or template, new setting with old code. Walk each runbook, recovery or re-creation
   procedure the diff touches or relies on through each state, including procedures written as
   history. Does any of them leave the old, weaker configuration in place while reporting success?
8. **What a check stops.** For any code or text that says a check refuses, blocks or prevents
   something, name who controls the input the check reads. If the party being refused controls it
   (the workflow file on their own branch or an old tag, a client-supplied header, a config they can
   edit), the check does not stop them. Test the claim against an edited copy and against the oldest
   ref or record that can still run (tags, release branches, old clients), not only against
   REVIEW_REF.

## Signals

| Signal | What it looks like |
| --- | --- |
| Credential reachable | A secret can end up somewhere a log reader, browser or repository reader sees it. |
| Missing ownership check | A client-supplied id is used without checking it belongs to the caller. |
| Missing permission | A new API call has no grant in the infrastructure code; it fails only in deployed environments. |
| Unsafe migration | Rollback does not restore the prior state, data is dropped, or irreversibility is unmarked. |
| Quieter safeguard | Threshold raised, window widened, check skipped, with no statement of what stops being caught. |
| Undocumented manual step | Production needs a human action after deploy that no ticket or PR section lists. |
| Silent in-between state | A procedure run between merge and the last hand step succeeds but leaves the old configuration live. |
| Check the actor controls | A doc or guard says X is refused, but the refused party chooses what the check reads, or older refs skip it. |
