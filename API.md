## HTTP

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

***

### GET  /data <a name="data"></a>

>Description: Returns dynamic data.
>
>Return value: JSON object with nested objects/array **system**, **channel **and **pitmaster**.
>
>**system**: _(JSON object)_
>+ time: _(long)_ current unix timestamp
>+ soc: _(int)_ state of charge in %
>+ charge: _(boolean)_ battery charging
>+ rssi: _(int)_ wifi strength in dBm
>+ unit: _(char)_ temperature unit "C" or "F"
>
>**channel**: _(JSON array with nested JSON channel objects for each channel)_
>+ number: _(int:[1,8])_ channel id
>+ name: _(String)_ name of channel
>+ typ: _(int)_ probe typ id from [/settings sensors array](#probe) 
>+ temp: _(float)_ temperature
>+ min: _(float)_ minimum temperature alarm 
>+ max: _(float)_ maximum temperature alarm
>+ alarm: _(boolean)_ channel alarm disabled/enabled
>+ color: _(String)_ channel color in hexadecimal
>
>**pitmaster**: _(JSON object)_
>+ channel: _(int:[1,8])_ channel number
>+ pid: _(int)_ pid profile id from [/settings pid array](#pid) 
>+ value: _(int)_ pitmaster value in %
>+ set: _(float)_ set temperature
>+ typ: _(String)_ pitmaster state could be "off" / "manual" / "auto" / "autotune"
>
>Example: 

`{"system":{"time":"1508849803","soc":43,"charge":false,"rssi":-62,"unit":"C"},
"channel":[{"number":1,"name":"Kanal 1","typ":8,"temp":19.90,"min":10.00,"max":25.00,"alarm":false,"color":"#0C4C88"},{"number":2,"name":"Kanal 2","typ":0,"temp":999.00,"min":10.00,"max":35.00,"alarm":false,"color":"#22B14C"}],
"pitmaster":{"channel":1,"pid":0,"value":0,"set":20.80,"typ":"off"}}`


***

### GET  /settings  <a name="settings"></a>

>Description: Returns static data.
>
>Return value: JSON object with nested objects/arrays **system**, **sensors**, **pid**, **aktor**, **iot**, **hardware **and **notification**.
>
>**system**:
>+ time: _(long)_ current unix timestamp
>+ ap: _(String)_ AP name
>+ host: _(String)_ host name
>+ language: _(String)_ system language
>+ unit: _(char)_ temperature unit "C" or "F"
>+ hwalarm: _(boolean)_ hardware alarm disabled/enabled
>+ fastmode: _(boolean)_ disabled/enabled
>+ version: _(String)_ current firmware version
>+ getupdate: _(String)_ firmware update version, "false" if no update available 
>+ autoupd: _(boolean)_ autosearch for updates disabled/enabled
>+ hwversion: _(String)_ hardware version from [/settings hardware array](#hardware)
>
>**sensors**: _(JSON array with Strings)_ possible temperature probes <a name="sensor"></a>
>
>**pid**:
>+ name
>+ id
>+ aktor
>+ Kp
>+ Ki
>+ Kd
>+ Kp_a
>+ Ki_a
>+ Kd_a
>+ DCmmin:
>+ DCmmax:
>
>**iot**:
>+ name
>
>**hardware**: _(JSON array with Strings)_ possible hardwareprobes <a name="sensor"></a>
>
>notification:


***

### GET  /info  <a name="info"></a>


***

### GET  /networklist  <a name="networklist"></a>


***

### POST  /setsystem  <a name="setsystem"></a>

>Description: Sets system parameters.
>
>Request Authentication: yes 
>
>Send value (in the POST request body): JSON system object (see **/settings**)
>
>Return value: _(text/plain)_ true/false 
>
>Remarks: Send the whole JSON system object with all keys or selected keys.
>
>Example:

`{"ap":"NANO-AP","host":"NANO-82e0b3","language":"de","unit":"C","hwalarm":false,"fastmode":false,"autoupd":true,"hwversion":"V1"}`


***

### POST  /setchannels  <a name="setchannels"></a>

>Description: Sets channel parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON nested channel object (see **/data**)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only one nested JSON object from the JSON channel array. Send the whole nested JSON object with all keys or selected keys.
>
>Example: 

`{"number":1,"name":"Kanal 1","typ":0,"temp":24.50,"min":10.00,"max":35.00,"alarm":false,"color":"#0C4C88"}`


***

### POST  /setpitmaster  <a name="setpitmaster"></a>

>Description: Sets pitmaster parameters.
>
>Request Authentication: yes 
>
>Arguments (in the POST request body): JSON pitmaster object (see **/data**)
>
>Return value: _(text/plain)_ true/false
>
>Remarks: Send only the whole JSON pitmaster object, otherwise it fails. 
>
>Example: 

`{"channel":1,"pid":0,"value":0,"set":50.00,"typ":"off"}`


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

`[{"name":"SSR SousVide","id":0,"aktor":0,"Kp":165.00,"Ki":0.59,"Kd":1000.00,"Kp_a":100.00,"Ki_a":0.08,"Kd_a":5.00,"DCmmin":0,"DCmmax":100}]`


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
>Remarks: Send the whole IoT object with all keys or selected keys.
>
>Example: 

`{"TSwrite":"","TShttp":"","TSuser":"","TSchID":"","TSshow8":false,"TSint":30,"TSon":false,"PMQhost":"192.168.2.1","PMQport":1883,"PMQuser":"","PMQpass":"","PMQqos":0,"PMQon":false,"PMQint":30,"TGon":1,"TGtoken":"","TGid":"","CLon":false,"CLtoken":"84ce370d7a2118d8","CLint":30}`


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
>Remarks: Sent parameters are only saved if Wifi connection could be established. Limit ssid to 32 characters and password to 63 characters. Possible password characters: &%_~!@#$^*()-+|={}[]:;<>?,./`Aa1234567890. Don’t use '\". 
>
>Example: 

`{"ssid":"xxx","password":"xxx"}`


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


***

### POST  /configreset  <a name="configreset"></a>

>Description: Resets configuration to default.
>
>Request Authentication: no 
>
>Arguments: no
>
>Return value: true/false 



