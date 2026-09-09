# Mage-OS NetSuite Connector

The Mage-OS NetSuite Connector connects a Mage-OS or Magento Open Source store directly to Oracle NetSuite. Products and stock come from NetSuite. Store orders and customer changes go to NetSuite. Cash sales, fulfillments, and refund records return to the store.

This wiki documents **`mage-os/module-netsuite-connector`**, module **`MageOS_NetSuiteConnector`**, in **Mage-OS Labs**. It is based on a review of [source commit `fec65e2`](https://github.com/mage-os-lab/module-netsuite-connector/commit/fec65e2b67e18da3d9d3bf4c007d3c7fd5228537) on **September 9, 2026**. The package is currently published as `dev-main`; no tagged release was present at review time.

The [Rocket Web documentation](https://wiki.rocketweb.com/books/rocketweb-netsuite-connector-for-magento-2) provided the starting point. Its older Magento 1 instructions, separate commercial add-ons, and unsupported commands have been separated from the behavior of this package. See the [page-by-page comparison](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Source-Documentation-Comparison).

## Start here

1. Read [Capabilities and architecture](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Architecture-and-Capabilities) and [Known limitations](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Known-Limitations) before selecting this version.
2. Follow [Installation](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Installation), then [NetSuite setup and connection](https://github.com/mage-os-lab/module-netsuite-connector/wiki/NetSuite-Setup).
3. Choose the required flows in [Configuration](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Configuration).
4. Configure [Products](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Product-Synchronization), [Customers](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Customer-Synchronization), [Orders](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Orders), and [Inventory](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Inventory).
5. Set up [Scheduling and CLI](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Scheduling-and-CLI), then verify the complete flow in a sandbox using [Testing and validation](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Testing-and-Validation).

## Operator guides

| Task | Guide |
| --- | --- |
| Import images and manage image ownership | [Product images](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Product-Images) |
| Map payment, shipping, order fields, and statuses | [Orders](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Orders) |
| Choose tax and discount behavior | [Taxes-and-Discounts](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Taxes-and-Discounts) |
| Exchange cash sales and import credit memos or cash refunds | [Invoices and refunds](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Invoices-and-Refunds) |
| Import fulfillments and tracking | [Shipments](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Shipments) |
| Inspect a failed job or recover processing | [Monitoring and troubleshooting](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Monitoring-and-Troubleshooting) |
| Find an exact setting or its shipped default | [Configuration reference](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Configuration-Reference) |
| Plan a move from Rocket Web modules | [Migration from Rocket Web](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Migration-from-Rocket-Web) |

## Developer guides

[Code map](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Code-Map) · [Extending the connector](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Extending-the-Connector) · [Testing and validation](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Testing-and-Validation) · [Source documentation comparison](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Source-Documentation-Comparison)

## Current limits

This is a development version. The review found source defects in location import, multi-location fulfillment mapping, constant product mappings, and queue warning counts. They are documented with code references in [Known limitations](https://github.com/mage-os-lab/module-netsuite-connector/wiki/Known-Limitations). PHP syntax checks passed; a complete Mage-OS installation and live NetSuite round trip were not run for this documentation review.

The connector uses SOAP with token-based authentication. Oracle has announced SOAP removal in NetSuite 2028.2 and restrictions on new TBA integrations beginning in 2027.1. See [NetSuite setup](https://github.com/mage-os-lab/module-netsuite-connector/wiki/NetSuite-Setup) for the current primary sources and planning implications.

The code was contributed by Rocket Web Inc. The [Composer manifest](https://github.com/mage-os-lab/module-netsuite-connector/blob/fec65e2b67e18da3d9d3bf4c007d3c7fd5228537/composer.json) declares OSL-3.0 and AFL-3.0; the repository includes [LICENSE.txt](https://github.com/mage-os-lab/module-netsuite-connector/blob/fec65e2b67e18da3d9d3bf4c007d3c7fd5228537/LICENSE.txt). No implementation schedule, throughput, or paid support commitment is established by this wiki.

## Getting help

For setup and troubleshooting, use the [NetSuite Connector support bot on Rocket Web](https://rocketweb.com/netsuite-connector-for-magento). Select **Open support chat** on the product page.

Use [GitHub Issues](https://github.com/mage-os-lab/module-netsuite-connector/issues) for reproducible defects and feature requests. Do not post credentials, customer data, private NetSuite records, or unredacted connector logs.
