# Welcome to the ioBroker.etamon wiki!

This adapter is meant to monitor ETA heating systems inside ioBroker. On initial launch, the adapter will automatically read the device specific menu structure of your heating system and fetch all values for monitoring. Please be aware that the adapter will create a specific variable setting called "etamon" in your heating system for improved performance.

**As a minimum requirement you will need**
1. ETA heating system such as PU15 or similar
2. ETA touch panel
3. Internet connection for your ETA device
4. Enable ETA XML Rest API (see: https://www.meineta.at/)

**When installing the adapter you will be guided through the setup**
1. Define local ETA device (http://10.0.0.1:8080/user/
2. Timeout (recommended ≥ 100.000 ms for initial setup or debugging, ≥ 20.000 in regular mode)