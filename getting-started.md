# Getting Started

This guide will help you get started with the Shopwise app and access its settings within your Shopify admin.

## Accessing the App Settings

The Shopwise application is managed from within the Shopify admin panel.

To access the app settings:

1. Go to your Shopify admin panel
2. Click on 'Apps' or use the search bar at the top
3. Look for the 'Shopwise' app
4. Click on the app to open its settings

![App Access](images/app-access.png)

## App Sections Overview

The Shopwise app contains the following 5 main sections:

![App Sections](images/app-sections.png)

For the Orderwise integration, we primarily work with:
- **Orderwise Integration** - Main configuration settings
- **Log Manager** - Monitoring and troubleshooting

## Prerequisites

Before you begin setting up the integration, ensure you have:

### Orderwise Access
- Admin access to your Orderwise instance
- Knowledge of your Orderwise base URL
- Ability to create API export definitions
- Access to e-commerce session management
- The two balance records on that session, created before the first order import. See [Balance records](balance-records.md)

### Shopify Access
- Admin access to your Shopify store
- Ability to install and configure apps
- Access to product and order management

### Technical Requirements
- Email address for notifications
- Understanding of your Orderwise data structure
- Knowledge of your Shopify product SKUs and variants

## Next Steps

Once you have access to the app settings, you're ready to:

1. **[Set up your Orderwise session](session-setup.md)** - Configure the e-commerce session
2. **[Create the balance records](balance-records.md)** - Discount and surcharge headers ShopWise needs before it imports orders
3. **[Configure the integration](orderwise-integration.md)** - Set up all mapping and sync settings
4. **[Test the connection](troubleshooting.md)** - Verify everything is working correctly

## Need Help Getting Started?

Raise a ticket on the **[ShopWise support form](https://form.asana.com/?k=b0S6P7EyAUXfP-KHvlFWRQ&d=1148996136280884)**. Do not email `support@rixxo.com`. The form works whether or not you are signed in to Asana. It asks for an issue type and an impact, and those decide how quickly we respond. See **[Support and SLAs](support.md)**.

## Support

If you encounter any issues during setup:
- Check the [Troubleshooting Guide](troubleshooting.md)
- Review the [Log Manager](troubleshooting.md#log-manager) for error details
- Raise a request on the [ShopWise support form](https://form.asana.com/?k=b0S6P7EyAUXfP-KHvlFWRQ&d=1148996136280884). Do not email `support@rixxo.com`. See [Support and SLAs](support.md)
- Ensure all prerequisites are met before proceeding

---

**Ready to continue?** Proceed to [Session Setup](session-setup.md) to configure your Orderwise e-commerce session.
