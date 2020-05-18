## JKraken config file
Jkraken requires a plain-text properties file to be specified at start time.   
The config file contains the different parameters the server uses to run
Example:
<pre>
# Private, do not publish your keys!
api=4381f74e-98cf-11ea-bb37-0242ac130002
papi=a4cc312c-98cf-11ea-bb37-0242ac177002

# APIs from https://docs.kraken.com/websockets/
public_ws=beta-ws.kraken.com
private_ws=beta-ws-auth.kraken.com

subscribe=true   # subscribe to private channels on start, default=false
connect_on_start=false # connect to Kraken Exchange on start, default=true
debug_messages=false # print to stdout all incoming messages from Kraken websocket, default=true        
</pre>

### Running from source
The main class is located under jk.app package: jk\app\JKrakenApp.java  
If you run from IntelliJ, under Run -> Edit Configurations -> VM options:
```
-DconfigFile=_path_to_your_config_file_
```
If you don't specify any config file the JKraken server won't start:  
```
jk.app.JKrakenApp: Missing configFile parameter (-DconfigFile=<path_to_config_file>
```
