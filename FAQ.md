## How can I get help with Vipps for Magento?

Vipps for Magento is developed by [Vaimo](https://www.vaimo.com), and the same developers who made
the plugin also help with improvements, maintenance and developer assistance.

If you are having a problem, please make sure that you are using the latest version:
https://github.com/vippsas/vipps-magento/releases

The best way to report a problem (or ask a question) is to use GitHub's built-in "issue" functionality:
[Issues](https://github.com/vippsas/vipps-magento/issues)

### How can I get help with Vipps (unrelated to Magento)?

See: [How to contact Vipps Integration](https://github.com/vippsas/vipps-developers/blob/master/contact.md).

## Why does it take so long after purchase before orders are created in Magento?

Vipps depends on a proper cron job configuration for background processing of orders. 
Failure to set it up properly means Vipps will not function as expected.

## How to enable debug mode / requests profiling

If you have experienced any issue with Vipps try to enable `Request Profiling` and `Debug` features under vipps payment configuration area: 

`Stores -> Configuration -> Sales -> Payment Methods -> Vipps`

![Screenshot of Vipps Configuration Area](src/images/vipps_basic.png?raw=true) 

After that, all information related to vipps payment module will be stored into two files `{project_root}/var/log/vipps_exception.log` or `{project_root}/var/log/vipps_debug.log`.

Requests Profiling is a page in Magento admin panel that helps you to track a communication between Vipps and Magento.
You can find the page under `System -> Vipps`

![Screenshot of Request Profiling Grid](src/images/request_profiling.png?raw=true)

On the page you can see the list of all requests for all orders that Magento sends to Vipps. 
By clicking on a link `Show` in an `Action` column of grid you can find appropriate response from Vipps.

Using built-in Magento grid filter you could find all requests per order that you are interested in.

## Quote Monitoring Tool

From 1.2.1 version we released Quote Monitoring.

It simplifies detection of failed order placement and identifies the root causes in cases of failure.

The monitoring tool is located under **System -> Vipps Payment -> Quote Monitoring**.
This page displays all orders that were attempted to be placed.
Each record in the list provides detailed information about order creation flow: current status, list of attempts, each attempt results.

Monitoring quote statuses explanation:

New - payment is initiated on the Vipps side.

Processing - Magento has started processing for initiated payment.

Placed - The order has been placed.

Expired - The customer has not approved payment for some time.

Placement Failed - All attempts were unsuccessful.

Canceled - The payment has been canceled (Cancellation can be initiated by the customer in Vipps or manually/automatically by Magento for Quotes in Placement Failed status)

Cancel Failed - Means failed to cancel payment. Record in this status require admin/developer interaction.

## Tax Calculation for Express Checkout
When enabling the Express checkout payment in the configuration area you may see a notification at the top of admin panel saying:
![Express Checkout notice](src/images/express-checkout-notice.png?raw=true)

This means that you should change Tax Calculation Settings to be based on **Shipping Origin**:
![Tax Calculation Settings](src/images/tax-origin-settings.png?raw=true)

Otherwise an issue with calculating delivery cost might occur.
