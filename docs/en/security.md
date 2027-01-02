# Security

## Done for you

- Passwords and sessions are only kept as fingerprints.
- After 8 wrong passwords for an account, the address that is wrong waits a minute.
- A visitor can send 600 requests a minute; `.limit(100)` accepts fewer.
- A form sent by another site is refused.
- Templates neutralise HTML.
- The browser runs no script written inside a page: put yours in a file of `static`, or
  change the rule with `.policy("..")`.
- The panel keeps a journal.
- Two-factor authentication, turned on by each person: see [Administration](administration.md#two-factor-authentication).

## Left to you

- Write `kinshasa::escape(..)` when you build HTML without a template.
- Serve the site in `https`, with `.https(..)` or a server in front: see [Going online](deployment.md).
- Give nobody the `data` folder or its copies.
- Never leave `.debug()` on a public site.

## Known limits

- The journal records the actions of the panel, not those of your pages.
- Nobody else has reviewed the security of this framework yet.
