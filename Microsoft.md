This guide provides step-by-step instructions for configuring Moonstone to use Microsoft Azure IoT. The IoT Cloud Platform configuration is a global configuration that will affect all gateways and devices.

![](https://github.com/arrow-acs/moonstone-docs/blob/master/kronos/azure-integration.png?raw=true)
 
# Requirements
* Azure Account
* Moonstone

Azure value - Moonstone value

Hostname - Host Name

Policy Name - Access Key Name

Primary Key - Access Key

Event Hub-compatible name - Event Hub Name

Event Hub-compatible endpoint - Event Hub Endpoint

Follow the steps below to complete the Azure IoT Hub table.

Complete the IoT Configuration settings form on the Arrow Connect Portal using the information from the table above matching your Azure values to the Arrow Connect form.

Step 1. Azure Settings

1. Log into Azure
1. Navigate to the IoT Hub
1. Click on the Name of your IoT Hub, take note of your IoT Hub Name
1. Click on **Overview**
1. Copy the **Hostname**
1. Click on **Shared access policies**
1. Note the Policy Name that has service connect and device connect permissions
1. Click on the **Policy Name**
1. Copy the **Primary Key** from the properties pane
1. Click on **Endpoints**,  **Events**
1. Copy the **Event Hub-compatible endpoint** from the properties pane


Step 2. Complete the IoT Configuration form

Complete the IoT Configuration settings form on the Arrow Connect Portal using the information from the Azure IoT Hub table matching Your Values to the Arrow Connect form.

1. Log into the Kronos portal
1. Click **Configuration**
1. Next click **Settings**
1. Click **IoT Configuration**
1. If not already selected, Select **Azure IoT**

## Troubleshooting

### Azure IoT Device Explorer

1. Download https://github.com/Azure/azure-iot-sdk-csharp/tree/master/tools/DeviceExplorer 
1. From Azure IoT Hub
1. Click on **Shared access policies**
1. Click on the **Policy Name** that has service connect and device connect permissions
1. Copy the **Connection String-primary Key** from the properties pane
1. Paste into the **IoT Hub Connection** String field
1. Click **Update**
1. Click on the **Management tab**, you should see your devices
1. Select a device by clicking on it
1. Click the **Data** tab
1. Click the **Monitor** button, you should see data

### IoT Hub Connection String

Endpoint=sb:// /;

SharedAccessKeyName=;

SharedAccessKey=;

EntityPath=;

HostName=

