When running, HAUTO provides an HTTP API to interact with the IoT devices.

This API provides functionality for Device Management, Device Control, etc.

# Device Management

## Get Device

Returns a Device

### Request

> GET `/devices/{device_id}`

#### Path Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `device_id` | integer | ID of the device we want to return |

### Response

#### Body

| Name | Type | Description |
| ---- | ---- | ----------- |
| `id` | integer | ID of the device |
| `natural_id` | string | Real world ID of the device |
| `name` | string | Name of the device |


## Get Device Details

TODO

## List Devices

TODO

## List Devices Details

TODO

## Add Device

TODO

## Update Device

TODO

## Remove Device

TODO


# Device Control

## Turn On


TODO

## Turn Off

TODO
