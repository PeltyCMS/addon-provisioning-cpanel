# cPanel / WHM

Auto-provision cPanel / WHM from PeltyCMS orders

Official **provisioning module** for [PeltyCMS](https://github.com/MythicalLTD/PeltyCMS) — identifier `provisioning-cpanel`.

## Why this addon

Providers who sell hosting, VPS, game panels or cloud and need auto-create on payment.

## Features

- Create services on **cPanel / WHM** when the customer pays
- Suspend, unsuspend and terminate follow the Pelty service lifecycle
- Map Pelty products to packages / plans on the remote panel
- API tokens stay in Pelty secrets
- MythicCloud panel linking for authenticated installs

## How it works

1. Install **cPanel / WHM** from the [Mythical marketplace](https://market.mythicalsystems.org/marketplace/product/provisioning-cpanel) (or Pelty Admin → Addons → Marketplace).
2. Open Pelty Admin and enter your cPanel / WHM credentials in the addon settings.
3. Attach it to the products / forms / login flows you care about.
4. New orders and sign-ins use cPanel / WHM automatically.

## Requirements

- A running PeltyCMS panel with WASM addons enabled
- Valid cPanel / WHM API / OAuth / panel credentials (depending on the integration)
- Outbound HTTPS from the panel to cPanel / WHM

## Get it

[cPanel / WHM on Mythical Marketplace](https://market.mythicalsystems.org/marketplace/product/provisioning-cpanel)

Free official build. Source for this package lives in this repository.

## Support

- Marketplace product page: https://market.mythicalsystems.org/marketplace/product/provisioning-cpanel
- PeltyCMS core: https://github.com/MythicalLTD/PeltyCMS
- Issues for this addon: use this repo’s Issues tab
