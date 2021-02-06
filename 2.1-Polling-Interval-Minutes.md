## Polling Interval Minutes

This setting takes a value in minutes that the application will check for updates to the orchestration file. The minimum value here is 15 minutes due to some windows restraints. This allows you to make remote changes to your orchestration file and the system will detect the changes and update your kiosk content. 

### JSON
```json
"pollingIntervalMinutes": value
```

### XML
```xml
<PollingIntervalMinutes>value</PollingIntervalMinutes>
```