** DRAFT **


action
endpoint
body


http://192.168.0.110:1400/MediaRenderer/AVTransport/Control

Everything after 1400 is the endpoint '/MediaRenderer/AVTransport/Control'

headers
'Content-Type' 'text/xml',
'SOAPACTION' action

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" 
            s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
  <s:Body>
    <u:Play xmlns:u="urn:schemas-upnp-org:service:AVTransport:1">
      <InstanceID>0</InstanceID>
      <Speed>1</Speed>
    </u:Play>
  </s:Body>
</s:Envelope>
```