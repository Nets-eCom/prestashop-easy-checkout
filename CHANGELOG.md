# Nexi Checkout - Prestashop Payment Module

|Module | Nets Easy Payment Module for Prestashop
|------|----------
|Author | `Nets eCom`
|Shop Version | `9+`
|Version | `2.3.2`
|Guide | https://developer.nexigroup.com/nexi-checkout/en-EU/docs/checkout-for-prestashop-prestashop/
|Github | https://github.com/Nets-eCom/prestashop-easy-checkout

## CHANGELOG
### Version 2.3.3 - Released 2026-11-30
- fix: small fixes. check object exist

### Version 2.3.2 - Released 2026-11-12
- chore: bump frontend dependencies to fix security vulnerabilities

### Version 2.3.1 - Released 2026-11-05
- fix: empty product reference falls back to id_product

### Version 2.3.0 - Released 2026-10-28
- feat: support MCP admin actions

### Version 2.2.1 - Released 2026-09-18
- fix: automatic presta validator fixes

### Version 2.2.0 - Released 2026-09-15
- fix: bump nexi-checkout/php-payment-sdk to 0.16
- feat: support bulk capture orders
- fix: discount item charge and refund

### Version 2.0.3 - Released 2026-07-31

- fix: configuration page submit when multistore enabled
- fix: change text on charge modal to black

### Version 2.0.2 - Released 2026-07-22

- fix: admin order view translations
- fix: enter config with no credentials
- fix: payment method configuration
- fix: prevent showing JSON in error messages

### Version 2.0.1 - Released 2026-07-08

- fix: saving last payment in split payment methods in configuration

### Version 2.0.0 - Released 2026-07-07

- **Payment flows** - Hosted and Embedded checkout flows.
- **Webhook support**: Full integration for real-time payment status updates.
- **Multi-store support**: Works with Prestashop multistore feature.
- **Payment method splitting**: Show one combined Nexi option or separate payment options in checkout
- **SDK integration**: Built-in support for our official SDK (`nexi-checkout/php-payment-sdk`).
- **PHP 8.4 support**: Stay up to date with the newest PHP release.
- **Layout enhancements**: Improved checkout design for a more seamless customer experience.
