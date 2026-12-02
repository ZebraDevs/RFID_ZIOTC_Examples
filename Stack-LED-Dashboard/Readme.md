# Stack-LED-Dashboard

This debian package can be loaded onto the FXR60 reader to control the on-board stack LED from a web page.

## Usage

The dashboard sends `PUT /cloud/stack-led` with a body such as:

```json
{ "color": "off", "brightness": "high", "flash": false, "seconds": 0 }
```

- color: red, amber, green, blue, off
- brightness: low, medium, high
- flash: true, false
- seconds: duration in seconds (0 = solid or flashing until changed)

After the application has been installed and started it can be browsed to at the readers address.

https://x.x.x.x:8181

## Building

The index.html file contains the webpage being displayed.

the keys folder is intially empty, and when is available will create a secure web socket by createing the CA and device certs on startup.
