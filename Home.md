# ttn2ts
TheThingsNetwork to ThingSpeak Proxy

## TTN Decoder
Go to "TTN -> Applications -> MY_APPLICATION_NAME -> Payload Formats -> decoder"

Add the following code:

> function Decoder(bytes) {
>
>  var temperature100 = (bytes[0] << 8) | bytes[1];
>
>  var humidity100 = (bytes[2] << 8) | bytes[3];
>
>  return { temperature: temperature100 / 100.0, humidity: humidity100 / 100.0 };
>
> }

## TTN HTTP Integration

Go to "TTN -> Applications -> MY_APPLICATION_NAME -> Integrations"

Add integration: **HTTP Integration**

Select Access Key: **default key**

Add URL (and use your TS API Key and TTN field names): 
> http://mali.si/ttn/?api_key=MY_TS_WRITE_API_KEY&field1=temperature&field2=humidity

_Proxy supports up to 8 field parameters._

 