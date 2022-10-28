The vibration sensor has been designed to operate as a collection data point of a host/gateway in the [Syracuza project](http://central1.myddns.me/proyecto) context.

## ESP-NOW communication
This is the preferred communication method between sensors and gateway, there is not something like slave - master roles as the protocol has been developed in tow way communications.

### Callback functions to send and received data
void **OnDataSent**(`const uint8_t` __*mac_addr__, `esp_now_send_status_t` __status__){ <br>
&nbsp;&nbsp; Serial.print("\r\nLast Packet Send Status:\t");<br>
&nbsp;&nbsp; Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Delivery Success" : "Delivery Fail");<br>
}

| Variable | Type | Description |
| --- | --- | --- |
| *mac_addr | const uint8_t | Address of the receiver (Host/Gateway) |
| status | esp_now_send_status_t | Return of ESP enumerator, containing the status of the package sent, see  official documentations at [ESP-NOW - ESP32](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_now.html)  for further details. |

This function then has to be register as a call back function at __Setup()__ algorithm's stage area. Using:

> `esp_now_register_send_cb`(__OnDataSent__)

With this configuration every time `esp_now_send;` is invoked `OnDataSent` will be called.


***
## The data2rec object
