# Omni REST hostnames

Last verified: **26 October 2026 (America/Winnipeg)**.

## Public test websites

These are all **4 public hostnames currently configured** in the live gateway and restaurant domain registry.

| Restaurant | Hostname | Website | Menu | Owner login |
| --- | --- | --- | --- | --- |
| Alfy's Noodle House | `omni-rest.51-79-102-231.sslip.io` | [Open website](https://omni-rest.51-79-102-231.sslip.io/) | [Open menu](https://omni-rest.51-79-102-231.sslip.io/menu) | [Sign in](https://omni-rest.51-79-102-231.sslip.io/admin/login) |
| Logan Corner Restaurant | `logan-corner.51-79-102-231.sslip.io` | [Open website](https://logan-corner.51-79-102-231.sslip.io/) | [Open menu](https://logan-corner.51-79-102-231.sslip.io/menu) | [Sign in](https://logan-corner.51-79-102-231.sslip.io/admin/login) |
| Juvian's Restaurant | `juvians-restaurant.51-79-102-231.sslip.io` | [Open website](https://juvians-restaurant.51-79-102-231.sslip.io/) | [Open menu](https://juvians-restaurant.51-79-102-231.sslip.io/menu) | [Sign in](https://juvians-restaurant.51-79-102-231.sslip.io/admin/login) |
| Mangkok International Cuisine | `mangkok-international-cuisine.51-79-102-231.sslip.io` | [Open website](https://mangkok-international-cuisine.51-79-102-231.sslip.io/) | [Open menu](https://mangkok-international-cuisine.51-79-102-231.sslip.io/menu) | [Sign in](https://mangkok-international-cuisine.51-79-102-231.sslip.io/admin/login) |

All four hostnames resolve to **51.79.102.231**. On the verification date, each website, menu and login page returned **HTTP 200 over trusted HTTPS**. Home and menu titles matched the intended restaurant. This check confirms that the login pages load; it does not test owner credentials.

## Admin access

Use the **Owner login** link for the intended restaurant. Usernames and passwords are supplied privately. This wiki is public, so active passwords are not stored here.

## Shared hosting and routing

All four websites use the same OVHcloud test server, application deployment and PostgreSQL database. Each restaurant has its own content and hostname mapping. The application uses the requested hostname to select the restaurant.

| Restaurant | Database slug |
| --- | --- |
| Alfy's Noodle House | `omni-rest-test` |
| Logan Corner Restaurant | `logan-corner` |
| Juvian's Restaurant | `juvians-restaurant` |
| Mangkok International Cuisine | `mangkok-international-cuisine` |

The original deployment's primary `SITE_HOST` remains `omni-rest.51-79-102-231.sslip.io`. The gateway's `PUBLIC_SITE_HOSTS`, API's `PUBLIC_SITE_ALLOWED_HOSTS`, and database's `restaurant_domains.host` contain all four public hostnames. Deployment configuration is described in [ops/deploy/README.md](https://github.com/Q-Kraken/omni-rest-infrastructure/blob/main/ops/deploy/README.md).

These are temporary test addresses provided through **sslip.io**, with the server IP embedded in each name. If the server IP changes, update the addresses and their configuration.

## Local development

The repository's default local development address is [menu.localhost:3000](http://menu.localhost:3000/), with [menu](http://menu.localhost:3000/menu) and [owner login](http://menu.localhost:3000/admin/login). It works on the developer's computer while the local stack is running. Development also supports `http://<restaurant-slug>.localhost:3000` for locally provisioned restaurants. These local addresses are separate from the public websites above; local availability was not checked for this inventory. See the [project README](https://github.com/Q-Kraken/omni-rest-infrastructure#one-command-local-phase-3-stack).

## Keeping this page current

When adding or changing a public hostname, update this table after confirming the gateway configuration, API allowed hosts and restaurant domain mapping agree. Check DNS, HTTPS, the restaurant identity, `/menu` and `/admin/login`.
