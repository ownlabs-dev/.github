<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ownlabs-icon-light.svg">
    <img src="assets/ownlabs-icon-dark.svg" alt="OwnLabs" width="72" height="72">
  </picture>
</p>

<h2 align="center">OwnLabs</h2>

Open-source software you run yourself, on your own server. Your data stays yours, and leaving is always possible: everything here is free software you can host, fork and change.

### Products

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ownmail-icon-light.svg"><img src="assets/ownmail-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[OwnMail](https://github.com/ownlabs-dev/ownmail)** | Your own mail server in one Go program, with mailboxes AI agents can use. Mail for your own domains, calendars and contacts, guided DNS records, two-factor sign-in, encrypted backups and updates on a click. AGPL-3.0. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ownbridge-icon-light.svg"><img src="assets/ownbridge-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[OwnBridge](https://github.com/ownlabs-dev/OwnBridge)** | Let AI programs use the mail, calendar and contact accounts you already have, at IONOS, mailbox.org, Fastmail or your own server, without moving your mailbox. Spaces of accounts with their own address, rights per account, sending only to chosen recipients or after your OK, and passwords sealed on your own server. **New:** first release v0.1.0. AGPL-3.0. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/owncms-icon-light.svg"><img src="assets/owncms-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[OwnCMS](https://github.com/ownlabs-dev/owncms)** | A content management system built for AI programs first, in one Go program on your own server. **Early stage:** sites, content types and entries with their history, tools for AI programs and a read API for websites work; images, search and webhooks come next. AGPL-3.0. |

### Building blocks

Small Go libraries the products are built on. Each one works on its own in your app.

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/sesam-icon-light.svg"><img src="assets/sesam-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[sesam](https://github.com/ownlabs-dev/sesam)** | Authentication you embed in your Go app: users, sessions and sign-in plugins, stored in your own database. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ablage-icon-light.svg"><img src="assets/ablage-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[ablage](https://github.com/ownlabs-dev/ablage)** | Typed repositories for Go on SQLite, Postgres and memory, with tenant scopes, soft delete and optimistic concurrency. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/panzerschrank-icon-light.svg"><img src="assets/panzerschrank-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[panzerschrank](https://github.com/ownlabs-dev/panzerschrank)** | Encrypt small secrets for your Go app's database: the key outside the database, each secret bound to its name. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/depot-icon-light.svg"><img src="assets/depot-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[depot](https://github.com/ownlabs-dev/depot)** | Store named blobs in S3, on SFTP (e.g. a Hetzner Storage Box) or in a local directory, behind one small interface. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bote-icon-light.svg"><img src="assets/bote-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[bote](https://github.com/ownlabs-dev/bote)** | Send messages such as e-mail from your Go app, behind one small interface: queued in your own database and retried until they are out, with the mail account's password kept encrypted. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/dnsprovider-icon-light.svg"><img src="assets/dnsprovider-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[dnsprovider](https://github.com/ownlabs-dev/dnsprovider)** | Read and change DNS records at Hetzner, Cloudflare, deSEC and INWX from Go, behind one interface, with a plan of the changes first. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bote-icon-light.svg"><img src="assets/bote-icon-dark.svg" alt="" width="32" height="32"></picture><br>**[bote](https://github.com/ownlabs-dev/bote)** | Send messages from Go apps through interchangeable channels (SMTP mail and your own), with a retrying outbox in your database and credentials sealed with panzerschrank. |

### Get involved

- Questions and ideas: the Discussions of each project.
- Bugs: the issues of each project.
- Security problems: please report them privately through the **Security** tab of the project ("Report a vulnerability"), never in a public issue.
