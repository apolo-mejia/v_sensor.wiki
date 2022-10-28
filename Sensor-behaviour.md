The vibration sensor has been designed to operate as a collection data point of a host/gateway in the [Syracuza project](http://central1.myddns.me/proyecto) context.

## ESP-NOW communication
This is the preferred communication method between sensors and gateway, there is not something like slave - master roles as the protocol has been developed in tow way communications.

### Callback functions to send and received data
void **OnDataSent**(_`_const uint8_t_`_ *mac_addr, esp_now_send_status_t status){
  Serial.print("\r\nLast Packet Send Status:\t");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Delivery Success" : "Delivery Fail");
}
 

***
## The data2rec object
