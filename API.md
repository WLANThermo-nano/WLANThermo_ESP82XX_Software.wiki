## HTTP

**Get data requests:**

* /data
* /settings
* /info
* /networklist


**Set data requests:**
* /setsystem
* /setchannels
* /setpitmaster
* /setpid
* /setIoT
* /setnetwork
* /setDC
* /setadmin


**Command requests:**
* /configreset
* /restart
* /stopwifi
* /clearwifi
* /networkscan
* /newtoken
* /checkupdate
* /updatestatus
* /update

***

POST  **/setsystem**

Description: Sets system parameters

Request Authentication: yes 

Send value (in the POST request body): JSON system object (see **/settings**)

Return value: _(text/plain)_ true/false

Example: 

`{"ap":"NANO-AP","host":"NANO-82e0b3","language":"de","unit":"C","hwalarm":false,"fastmode":false,"autoupd":true,"hwversion":"V1"}`

Remarks: Send the whole JSON system object with all keys or selected keys.

***

POST  **/setchannels**

>Description: Sets channel parameters.

>Request Authentication: yes 

>Arguments (in the POST request body): JSON nested channel object (see **/data**)

>Return value: (text/plain) true/false

>Remarks: Send only one nested JSON object from the JSON channel array. Send the whole nested JSON object with all keys or selected keys.

Example: 

`{"number":1,"name":"Kanal 1","typ":0,"temp":24.50,"min":10.00,"max":35.00,"alarm":false,"color":"#0C4C88"}`


