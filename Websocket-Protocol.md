# Commands

### `{"SetConfig": config}`

Update the configuration.

### `"DefaultConfig"`

Reset the configuration to the default.

### `{"SendMessage": {"addr": 12345, "data": "Message Content"}}`

Send an alphanumeric POCSAG message to the specified address. 

### `"GetConfig"`

Get the current configuration.

### `"GetVersion"`

Get the version of RustPager.

### `"GetStatus"`

Get the current status.

### `"Shutdown"`

Shutdown RustPager.

### `"Restart"`
  
Restarts the connection and the scheduler.

# Responses

## Status

### Fields
| Name         | Type           | Description                                    |
| ------------ |----------------|------------------------------------------------|
| connected    | boolean        | `true` if RustPager is connected to the master |
| transmitting | boolean        | `true` if RustPager is currently transmitting  |
| timeslots    | [boolean]      | The time slot configuration                    |

### Example

```json
{
  "Status": {
    "connected": true,
    "transmitting": false,
    "timeslots": {
      "slots": [false, false, true, true, false, false, true, false,
                false, false, false, false, true, true, false, true]
    }
  }
}
```