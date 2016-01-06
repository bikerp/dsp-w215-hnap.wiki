#Initialization

In order to connect the plug into your wifi you must do following:<br>
* retrieve RadioID
* obtain WLAN information (you can use build-in survey of available WLANs)
* set AP client

### Retrieve RadioID
Submit request for action `GetWLanRadios`
```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <GetWLanRadios xmlns="http://purenetworks.com/HNAP1/"/>
  </soap:Body>
</soap:Envelope>
```

In the response you get `<RadioID>RADIO_2.4GHz</RadioID>` which you use for subsequent requests.

### Run survey of wireless networks
Submit request for action `SetTriggerWirelessSiteSurvey` and include `RadioID' retrieved from previous step.
```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <SetTriggerWirelessSiteSurvey xmlns="http://purenetworks.com/HNAP1/">
      <RadioID>RADIO_2.4GHz</RadioID>
    </SetTriggerWirelessSiteSurvey>
  </soap:Body>
</soap:Envelope>
```