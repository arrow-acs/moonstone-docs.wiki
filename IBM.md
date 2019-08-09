Step-by-step guide for connecting your Moonstone to IBM Watson IoT Platform. The IoT Cloud Platform configuration is a global configuration that will affect all gateways and devices.

![](https://github.com/arrow-acs/moonstone-docs/blob/master/kronos/amazon-integration.png?raw=true)
 
## Requirements
* IBM Bluemix Account
* Moonstone

## Summary
To connect moonstone to the IBM Watson IoT Platform, we need three strings:
1. Organization
1. API Key
1. Auth Token

This page will explain how to configure the IoT Platform to get those three strings, so you can use IBM to ingest your Arrow Connect device data.

Step 1. Create an IoT Watson Platform

1. Log into **IBM Bluemix**
1. Click **Catalog** in upper-right corner
1. Search for "**Internet of Things Platform**"
1. Select **Internet of Things Platform** under the "Internet of Things" Services
1. Read through the info page, and click **Create**(Use Lite plan unless more capable plans are required)
1. Click **Launch** to enter your IoT Platform

 
Note your Organization's ID in the upper-right corner (e.g. 4ksshc).

Step 2. Generate a Watson IoT Application Key & Authentication Token

From the IoT Platform's dashboard:

1. Click **Apps** on the left-hand side (protractor icon).
1. Click **Generate API Key**
1. Select **Standard Application** as the role.
1. Enter a comment if desired.
1. COPY DOWN THE Authentication Token and the API Key (You won't be able to get the auth token after clicking generate)
1. Click **Generate**
 
Now you should have all three strings we need for the Arrow Connect portal.

Step 3. Connect Arrow Connect to IBM

From the Arrow Connect portal:

1. Click **Configuration**
1. Next Click **Settings**
1. Click IoT **Configuration**
1. Select the IBM IoT radio button
1. Plug the three strings from above into the matching text boxes
 
Click Test Connection, then look for a green "Success" message in the upper-right corner.
If the connection was made, click Save. You should get another green success message in the upper-right corner.

Step 4. Monitor IBM IoT Platform Devices

Restart your gateway, after devices are provisioned, you should see them automatically pop up in the IBM IoT Platform's Device view.

From the Dashboard, click Devices. The list should populate with all gateway's and devices that have posted telemetry.
 
Click a device to view recent telemetry and sensor information.
