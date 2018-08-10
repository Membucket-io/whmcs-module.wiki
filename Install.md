This guide will step you through the process of installing the Membucket.io Provisioning module for WHMCS, and creating your first product to utilize the automated integration. [Select a Release](https://github.com/Membucket-io/whmcs-module/releases)

Make sure it supports your version of WHMCS.  Releases will target the latest stable version, unless specifically stated on the description of that release.

## Installation

### Using the Command Line

```
cd /tmp && mkdir membucket-whmcs
curl -sSL https://github.com/Membucket-io/whmcs-module/archive/0.1.tar.gz | tar xvz -C membucket-whmcs
cp -Rf membucket-whmcs/*/modules/servers/membucketio ${HOME}/public_html/modules/servers/
```

### Using a File Manager

* Extract the zip file or tar archive
* Upload only `modules/servers/membucketio` to your installation's `modules/servers` folder.

## Get the Membucket Access Hash

On the cPanel machine with Membucket installed, run the following command:

```
cat ~/.membucket; echo
```

Copy the resulting string for use in the next step, but do not share this with anyone.

If you do not have this file, you can run the `membucket generate-key` command to make one.

## Server Configuration

Under **Setup > Products/Services > Servers** and choose **Add New Server**.

- **Name** is friendly text (server short hostname for example) to designate the server
- **Hostname** should match the FQDN of the cPanel machine with Membucket
- **IP Address** must be the primary IP address of the cpanel machine with Membucket
- **Type** must be `Membucket.io for cPanel`
- **Username** must be `root`
- **Password** must be the access hash (see above).

## Creating Product Addons

Membucket is intended to be sold as a product addon.

Browse to **Setup > Products/Services > Product Addons** and choose **Add New Addon**.

- On the **Details** tab
  - We recommend ticking "Show addon during initial product order process"
- On the **Pricing** tab
  - **Payment Type** Recurring
  - **Price** at least US$1.00 **Monthly**
  - Tick **Enable**
- On the **Module Settings** tab
  - **Product Type** Other
  - **Module Name** Membucket.io for cPanel
  - **Buckets**
- On the **Applicable Products** tab
  - Select all cPanel Shared Hosting plans you have