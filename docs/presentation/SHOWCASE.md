<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Storage & Backup for Blesta"></p>

# HiTechCloud Storage & Backup for Blesta: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Blesta packages backed by HiTechCloud Storage & Backup, ordered and renewed for you.

Download: [PowerPoint](hitechcloud-blesta-storage-en.pptx) · [PDF](hitechcloud-blesta-storage-en.pdf)

## Object storage and backup under your own brand

| Before | With this project |
| --- | --- |
| Storage plans are created by hand and S3 keys sent by email | addService places the order and pays it from your credit |
| A failed payment can turn into a second order | IDs are kept; a Pay upstream invoice button settles the open invoice |
| Customers ask support for S3 keys and new buckets | The HiTechCloud tab shows the service to staff and customer |

## What the Blesta module does

<img src="images/features-en.png" alt="Order from addService; HiTechCloud tab; Renewal; Product import; Explicit suspension; Upgrade and cancel">

## From paid invoice to usable storage

<img src="images/flow-en.png" alt="Service activated → Order sent → Credit payment → Storage ready">

## Inside the module folder

| Part | What it does |
| --- | --- |
| hitechcloud_storage.php | Module class for this group, built on BaseModule of the core |
| config.json | Module name, version and description for Blesta |
| views/default/ | Account form, manage page with product import, actions tab |
| language/en_us/ | Interface texts |
| vendor/ (release zip) | hitechcloud-blesta-core and the HiTechCloud PHP SDK |

## Install on Blesta

1. Extract the release zip into components/modules/
2. Install the module, add an account with OTE sandbox and token
3. Use Import products, or create a package by hand
4. Review prices and activate the packages

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-storage-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Storage & Backup
# add account: OTE sandbox, token hbuat_...
# manage page: Import products
```

## Check these before you sell

- **Not run in a real Blesta yet.** No Blesta licence was available. API calls ran on OTE; the Blesta side has unit tests with stubs. Try staging first
- **Requirements.** Blesta 5.x or 6.x, PHP 8.2+, a HiTechCloud account with a personal token and enough credit
- **Billed from creation.** HiTechCloud bills your account when the service is created. Withdrawing a cancellation is not possible through the API
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when Blesta shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-blesta-storage-en.pdf)
