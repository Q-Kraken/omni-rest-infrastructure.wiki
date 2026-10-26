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

Use the **Owner login** link for the intended restaurant. Credentials are kept in **Bitwarden → Omni-rest-infra → Default collection**. The links below open private vault entries and require authorized Bitwarden access. This wiki is public, so active passwords are not stored here.

| Restaurant | Admin username | Private login and password |
| --- | --- | --- |
| Alfy's Noodle House | `owner@omni-rest.51-79-102-231.sslip.io` | [Open Bitwarden entry](https://vault.bitwarden.com/#/organizations/6ab68573-7b07-4f47-a597-b4ef017ad49e/vault?type=login&action=view&itemId=cfbda758-5f35-4715-a5d7-b4ef017bcdcb) |
| Logan Corner Restaurant | `owner@logan-corner.51-79-102-231.sslip.io` | [Open Bitwarden entry](https://vault.bitwarden.com/#/organizations/6ab68573-7b07-4f47-a597-b4ef017ad49e/vault?type=login&action=view&itemId=5a946f3e-f5fe-4fbf-aec7-b4ef017d51d8) |
| Juvian's Restaurant | `owner@juvians-restaurant.51-79-102-231.sslip.io` | [Open Bitwarden entry](https://vault.bitwarden.com/#/organizations/6ab68573-7b07-4f47-a597-b4ef017ad49e/vault?type=login&action=view&itemId=dea9eced-d047-486f-9672-b4ef017b272b) |
| Mangkok International Cuisine | `owner@mangkok-international-cuisine.51-79-102-231.sslip.io` | [Open Bitwarden entry](https://vault.bitwarden.com/#/organizations/6ab68573-7b07-4f47-a597-b4ef017ad49e/vault?type=login&action=view&itemId=a6d27b22-04a7-431d-b56e-b4ef017e97e5) |

Mangkok's new account was provisioned and tested on **26 October 2026**, including login, session, admin access and a single active membership for Mangkok. Its Bitwarden URI uses **Host** matching to keep autofill specific to the Mangkok hostname. The other three vault entries already existed and were not changed or retested during this update.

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
