## HTTP <a name="HTTP"></a>

**Get data requests:**

* [/data](#data)
* [/settings](#settings)
* [/info](#info)
* [/networklist](#networklist)


**Set data requests:**
* [/setsystem](#setsystem)
* [/setchannels](#setchannels)
* [/setpitmaster](#setpitmaster)
* [/setpid](#setpid)
* [/setIoT](#setIoT)
* [/setnetwork](#setnetwork)
* [/setDC](#setDC)
* [/setadmin](#setadmin)
* [/setapi](#setapi)


**Command requests:**
* [/configreset](#configreset)
* /restart
* /stopwifi
* /clearwifi
* /networkscan
* /newtoken
* /checkupdate
* /updatestatus
* /update
* [/url.json](#urljson)

***

### GET  /data <a name="data"></a>

>Description: Returns dynamic data.
>
>Return value: JSON object with nested objects/array **system**, **channel** and **pitmaster**.
>
>**system**: _(JSON object)_
>+ time: _(long)_ current unix timestamp
>+ unit: _(char)_ temperature unit  "C" = Celsius or "F" = Fahrenheit
>+ soc: _(int)_ state of charge in %
>+ charge: _(boolean)_ battery charging off/on
>+ rssi: _(int)_ wifi strength in dBm
>+ online: _(int)_ cloud status (0 = not connected, 1 = standby, 2 = connected)
>
>**channel**: _(JSON array with nested JSON channel objects for each channel)_ <a name="channel"></a>
>+ number: _(int)_ channel id
>+ name: _(String)_ name of channel
>+ typ: _(int)_ probe typ id, matching order in /settings [JSON sensor array](#sensor) 
>+ temp: _(float)_ current temperature
>+ min: _(float)_ minimum temperature alarm 
>+ max: _(float)_ maximum temperature alarm
>+ alarm: _(int)_ channel alarm configuration (0 = off, 1 = push, 2 = buzzer, 3 = push + buzzer)
>+ color: _(String)_ channel color in hexadecimal
>
>**pitmaster**: _(JSON object)_ <a name="pitmaster"></a>
>+ type: _(JSON array with Strings)_ available pitmaster states ("off" / "manual" / "auto") <a name="pitmastertyp"></a>
>+ pm: _(JSON array with nested JSON pitmaster objects)_ <a name="pm"></a>
>>+ id: _(int)_ pitmaster id
>>+ channel: _(int)_ channel number, matching possible channels in /data [JSON channel array](#channel)
>>+ pid: _(int)_ pid profile id, matching profile in /settings [JSON pid array](#pid) 
>>+ value: _(int)_ pitmaster value in % (only writeable in pitmaster state "manual")
>>+ set: _(float)_ set temperature (only writeable in pitmaster state = "auto")
>>+ typ: _(String)_ pitmaster state, matching possible [states](#pitmastertyp)
>>+ set_color: _(String)_ set value color in hexadecimal
>>+ value_color: _(String)_ pitmaster value color in hexadecimal
>
>Example: 

`{"system":{"time":"1598290195","unit":"C","soc":18,"charge":false,"rssi":31,"online":0},"channel":[{"number":1,"name":"Kanal 1","typ":0,"temp":999.00,"min":10.00,"max":35.00,"alarm":0,"color":"#0C4C88"},{"number":2,"name":"Kanal 2","typ":0,"temp":999.00,"min":10.00,"max":35.00,"alarm":0,"color":"#22B14C"}],"pitmaster":{"type":["off","manual","auto"],"pm":[{"id":0,"channel":1,"pid":0,"value":0,"set":50.00,"typ":"off","set_color":"#ff0000","value_color":"#000000"}]}}`

[up](#HTTP)
***

### GET  /settings  <a name="settings"></a>

>Description: Returns static data.
>
>Return value: JSON object with nested objects/arrays **system**, **sensors**, **pid**, **aktor**, **iot**, **hardware** and **notification**.
>
>**device**: _(JSON object)_
>+ device: _(String)_ device description ("nano", "mini", "link")
>+ serial: _(String)_ serial number (unique for a one device)
>+ hw_version: _(String)_ hardware version of device, matching Strings in /settings [JSON hardware array](#hardware)
>+ sw_version: _(String)_ software version of device
>+ api_version: _(String)_ api version
>+ language: _(String)_ system language
>
>**system**:
>+ time: _(long)_ current unix timestamp
>+ unit: _(char)_ temperature unit "C" = Celsius or "F" = Fahrenheit
>+ ap: _(String)_ AP name
>+ host: _(String)_ host name
>+ language: _(String)_ system language
>+ version: _(String)_ current firmware version
>+ getupdate: _(String)_ firmware update version, "false" if no update available 
>+ autoupd: _(boolean)_ autosearch for updates disabled/enabled
>+ hwversion: _(String)_ hardware version, matching Strings in /settings [JSON hardware array](#hardware)
>
>**sensors**: _(JSON array with Strings)_ possible temperature probes <a name="sensor"></a>
>
>**pid**: _(JSON array with nested JSON pid objects for each profil)_ <a name="pid"></a>
>+ name: _(String)_ profil name
>+ id: _(int)_ profil id
>+ aktor: _(int)_ pitmaster actor, matching Strings in /settings [JSON aktor array](#aktor)
>+ Kp: _(float)_ proportional factor
>+ Ki: _(float)_ integral factor
>+ Kd: _(float)_ differential factor
>+ DCmmin: _(int)_
>+ DCmmax: _(int)_
>+ opl: _(boolean)_ open lid detection enable/disable
>+ tune: _(boolean)_ autotune process enable/disable **(currently not in use)**
>+ jp: _(int)_ jump power value [10-100]
>
>**aktor**: _(JSON array with Strings)_ <a name="aktor"></a>
>
>**iot**: _(JSON object)_
>+ PMQhost: _(String)_ MQTT host name
>+ PMQport: _(int)_ MQTT port
>+ PMQuser: _(String)_ MQTT user name
>+ PMQpass: _(String)_ MQTT password
>+ PMQqos: _(int)_ MQTT QoS
>+ PMQon: _(boolean)_ MQTT enable/disable
>+ PMQint: _(int)_ MQTT send interval
>+ CLon: _(boolean)_ Cloud enable/disable
>+ CLtoken: _(String)_ Cloud token
>+ CLint: _(int)_ Cloud send interval
>+ CLurl: _(String)_ Cloud url
>
>**hardware**: _(JSON array with Strings)_ possible hardware versions <a name="hardware"></a>
>
>**notes**: _(JSON object)_ possible notification services <a name="notification"></a>
>+ ext: _(JSON object)_ external notification service
>>+ on: _(int)_ notification status (0 = off, 1 = on, 2 = test message [temporary state])
>>+ token: _(String)_ notification service token
>>+ token: _(String)_ notification service id
>>+ repeat: _(int)_ notification send replay [1-10]
>>+ service: _(int)_ notification service matching order in [services](#services) 
>>+ services: _(JSON array)_ possible external notification services <a name="services"></a>
>
>
>Example:

`{"device":{"device":"nano","serial":"c111xx","hw_version":"v2","sw_version":"v1.0.6","api_version":"1","language":"de"},"system":{"time":"1598290329","unit":"C","ap":"NANO-AP","host":"NANO-c111xx","language":"de","version":"v1.0.6","getupdate":"false","autoupd":true,"hwversion":"V1+"},"hardware":["V1","V1+"],"api":{"version":"1"},"sensors":["1000K/Maverick","Fantast-Neu","Fantast","100K/iGrill2","ET-73","Perfektion","50K","Inkbird","100K6A1B","Weber_6743","Santos","5K3A1B"],"pid":[{"name":"SSR SousVide","id":0,"aktor":0,"Kp":104.00,"Ki":0.20,"Kd":0.00,"DCmmin":0.00,"DCmmax":100.00,"opl":0,"tune":0,"jp":100},{"name":"TITAN 50x50","id":1,"aktor":1,"Kp":3.80,"Ki":0.01,"Kd":128.00,"DCmmin":25.00,"DCmmax":100.00,"opl":0,"tune":0,"jp":70},{"name":"Kamado 50x50","id":2,"aktor":1,"Kp":7.00,"Ki":0.02,"Kd":630.00,"DCmmin":25.00,"DCmmax":100.00,"opl":0,"tune":0,"jp":70}],"aktor":["SSR","FAN","SERVO"],"iot":{"PMQhost":"192.168.2.1","PMQport":1883,"PMQuser":"","PMQpass":"","PMQqos":0,"PMQon":false,"PMQint":30,"CLon":true,"CLtoken":"c111xx052e6c438d","CLint":30,"CLurl":"cloud.wlanthermo.de/index.html"},"notes":{"fcm":[],"ext":{"on":0,"token":"","id":"","repeat":1,"service":0,"services":["telegram","pushover"]}}}`

[up](#HTTP)
***

### GET  /info  <a name="info"></a>

[up](#HTTP)
***

### GET  /networklist  <a name="networklist"></a>

[up](#HTTP)
***

### POST  /setsystem  <a name="setsystem"></a>

>Description: Sets system parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON system object (see [**/settings**](#settings))
>
>**Used keys in JSON system object:**
>+ ap: _(String: max. 13 character, UTF8)_ AP name
>+ host: _(String: max. 13 character, UTF8)_ host name
>+ language: _(String: ["de"])_ system language
>+ unit: _(char: ["C", "F"])_ temperature unit
>+ autoupd: _(boolean)_ autosearch for updates disabled/enabled
>+ hwversion: _(String: [JSON hardware array](#hardware))_ hardware version 
>
>Return value: _(text/plain)_ true/false 
>
>Remarks: Send the whole JSON system object with all keys or selected keys.
>
>Example:

`{"ap":"NANO-AP","host":"NANO-82e0b3","language":"de","unit":"C","autoupd":true}`

[up](#HTTP)
***

### POST  /setchannels  <a name="setchannels"></a>

>Description: Sets channel parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON nested channel object (see [**/data**](#data))
>
>**Used keys in JSON channel object:**
>+ number: _(int: [1, 8])_ channel id
>+ name: _(String: max. 10 character, UTF8)_ name of channel
>+ typ: _(int:[[JSON sensors array](#probe)])_ probe typ id 
>+ min: _(float: [-30.0, 999.9])_ minimum temperature alarm 
>+ max: _(float: [-30.0, 999.9])_ maximum temperature alarm
>+ alarm: _(int)_ channel alarm configuration (0 = off, 1 = push, 2 = buzzer, 3 = push + buzzer)
>+ color: _(String: woher?)_ channel color in hexadecimal
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only one nested JSON object from the JSON channel array. Send the whole nested JSON object with all keys or selected keys.
>
>Example: 

`{"number":1,"name":"Kanal 1","typ":0,"temp":24.50,"min":10.00,"max":35.00,"alarm":0,"color":"#0C4C88"}`

[up](#HTTP)
***

### POST  /setpitmaster  <a name="setpitmaster"></a>

>Description: Sets pitmaster parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON pitmaster array with nested pitmaster objects (see [**/data**](#data))
>
>**Used keys in JSON pitmaster object:**
>+ id: _(int: [0, 1])_ pitmaster id
>+ channel: _(int: [1, 8])_ channel number, only used for "auto" and "autotune"
>+ pid: _(int: [[JSON pid array](#pid)])_ pid profile id  
>+ value: _(int: [0, 100])_ pitmaster value in %, only used for "manual"
>+ set: _(float: [0.0, 999.9])_ set temperature, only used for "auto" and "autotune"
>+ typ: _(String: ["off", "manual", "auto", "autotune"])_ pitmaster state
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only a complete nested JSON pitmaster object (or more objects) in the JSON array, otherwise it fails. 
>
>Example: 

`[{"id":0,"channel":1,"pid":0,"value":0,"set":50.00,"typ":"off"}]`

[up](#HTTP)
***

### POST  /setpid  <a name="setpid"></a>

>Description: Sets pid parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON pid array with nested objects (see **/settings**)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send one or more nested JSON objects in the JSON pid array.
>
>Example: 

`[{"name":"SSR SousVide","id":0,"aktor":0,"Kp":165.00,"Ki":0.59,"Kd":1000.00,"DCmmin":0,"DCmmax":100,"opl":0,"tune":0,"jp":70.00}]`

[up](#HTTP)
***

### POST  /setIoT  <a name="setIoT"></a>

>Description: Sets IoT parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON IoT object (see **/settings**)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send the complete IoT object with all keys or selected keys.
>
>Example: 

`{"PMQhost":"192.168.2.1","PMQport":1883,"PMQuser":"","PMQpass":"","PMQqos":0,"PMQon":false,"PMQint":30,"TGon":1,"TGtoken":"","TGid":"","CLon":false,"CLtoken":"84ce370d7a2118d8","CLint":30}`

[up](#HTTP)
***

### POST  /setnetwork  <a name="setnetwork"></a>

>Description: Starts WiFi connection test with sent network parameters (ssid, password).
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON object with keys ssid and password (see Example)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Sent ssid and password are only saved if Wifi connection could be established. Limit ssid to 32 characters and password to 63 characters. Possible password characters: &%_~!@#$^*()-+|={}[]:;<>?,./`Aa1234567890. Don’t use '\". 
>
>Example: 

`{"ssid":"xxx","password":"xxx"}`

[up](#HTTP)
***

### GET /setDC  <a name="setDC"></a>

>Description: Starts DC limits test with sent min or max value.
>
>Request Authentication: yes 
>
>Arguments (added to url): 
>* _(int)_ aktor, describes the used aktor as id from the JSON aktor object (see **/settings**)
>* _(boolean)_ dc, describes whether min (false) or max (true) limit is to be tested
>* _(int)_ val, describes the value to be tested from 0 to 100
>
>Return value: _(text/plain)_ true/false
>
>Example: 

`/setDC?aktor=1&dc=0&val=100`

[up](#HTTP)
***

### POST  /setadmin  <a name="setadmin"></a>

>Description: Change password for admin profil.
>
>Request Authentication: yes 
>
>Arguments (form-data): (char) wwwpassword, describes the new password
>
>Return value: _(text/plain)_ true/false 
>
>Remarks: For Request Authentication use old password.
>
>Example: 

[up](#HTTP)
***

### POST  /setapi  <a name="setapi"></a>

>Description: Change API settings (Server-URLs, Update informations, Connection states).
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON API object
>
>Return value: _(text/plain)_ true/false 
>
>Remarks:
>
>Example: 

`{"url":{{"api":{"host":"xxx","page":"/"},{"cloud":{"host":"xxx","page":"/"},...},"update":{"available":true,...},... }`

[up](#HTTP)
***

### POST  /configreset  <a name="configreset"></a>

>Description: Resets configuration to default.
>
>Request Authentication: no 
>
>Arguments: no
>
>Return value: true/false 

[up](#HTTP)
***

### POST  /url.json <a name="urljson"></a>

>Description: Shows API Server URLs.
>
>Request Authentication: no 
>
>Arguments: no
>
>Return value: API Server URLs JSON Object. 

[up](#HTTP)
