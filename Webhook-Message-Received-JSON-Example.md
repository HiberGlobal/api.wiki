```
{
  "modemMessageReceived": {
    "organization": "hiber",
    "modemNumber": "AAAA AAAA",
    "modemExternalDeviceId": "AAFFDDCCFFRR",
    "message": {
      "modemNumber": "AAAA AAAA",
      "sentAt": {
        "timestamp": "2020-04-14T04:22:00Z",
        "textual": "2020-04-14T04:22:00Z"
      },
      "location": {
        "latitude": 20.222,
        "longitude": 30.33299
      },
      "body": "ZXhhbXBsZQ==",
      "receivedAt": {
        "timestamp": "2020-04-14T08:34:20.486Z",
        "textual": "2020-04-14T08:34:20.486Z"
      },
      "messageId": "250982",
      "bodyBytes": {
        "bytes": "ZXhhbXBsZQ==",
        "hex": "6578616D706C65"
      },
      "bodyParsed": [{
        "parserId": 1,
        "parserName": "text",
        "result": {
          "text": "example"
        }
      }],
      "bodyParsedSuccessfully": true
    },
    "tags": [{
      "id": "1",
      "label": {
        "name": "example-tag"
      }
    }],
    "title": "New test message from modem AAAA AAAA was received. It was sent at 2020-04-14 04:22:00Z.",
    "description": "A new test message from modem AAAA AAAA was received and decrypted at 2020-04-14 08:34:20.486Z:\nThe message was sent at 2020-04-14 04:22:00Z with location (20.222,30.33299).\nIt contained the following body (hex): \n 6578616D706C65\n\nIts body was parsed by:\n - text: {\"text\":\"example\"}\n",
    "time": {
      "timestamp": "2020-04-14T08:34:20.486Z",
      "textual": "2020-04-14T08:34:20.486Z"
    }
  }
}
```