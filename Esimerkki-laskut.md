## datat

body: 

    {
      "orderId": "0001",
      "machineId": "0001",
      "serverId": "0001",
      "successUrl": "http://www.example.com/success",
      "failureUrl": "http://www.example.com/success",
      "paymentStrategy": "mobilepay",
      "amount": 1.00,
      "properties": [
        {
          "key": "name",
          "value": "testilaitos"
        },
        {
          "key": "locationId",
          "value": "00001"
        }
      ]
    }

path: `/v1/transactions`

clientId: `test-client`

secretKey: `mega-secret`

## Hmacin laskennan pohjanan käytetty sisältö:

    /v1/transactions|{
      "orderId": "0001",
      "machineId": "0001",
      "serverId": "0001",
      "successUrl": "http://www.example.com/success",
      "failureUrl": "http://www.example.com/success",
      "paymentStrategy": "mobilepay",
      "amount": 1.00,
      "properties": [
        {
          "key": "name",
          "value": "testilaitos"
        },
        {
          "key": "locationId",
          "value": "00001"
        }
      ]
    }

## Laskettu hmac

    /XIvnfLmzVDqkyCYs3/JFugrMqIz2UeN3iHXNYsF7UI=

## Authorization -headerin sisältö: 

    dGVzdC1jbGllbnQ6L1hJdm5mTG16VkRxa3lDWXMzL0pGdWdyTXFJejJVZU4zaUhYTllzRjdVST0=