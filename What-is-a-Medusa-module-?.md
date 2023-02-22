Medusa modules are customised Frida scripts that can be combined and run under a Frida session. At the time of writing this wiki, Medusa counts more than 90 modules classified according to their usage in the following categories:

>backdoor, cordova, services, code_loading, webviews, intents, spyware, encryption, clipboard, bluetooth, sms_fraud, content_providers, helpers, exploits, file_system, db_queries, sockets, compression, clickers, base64, runtime, firebase, http_communications, JNICalls, flutter

As the names imply, each one of these categories contains modules that can be used to hook relative API calls. For example the "intents" category includes the following modules:

- intents/incoming_intents           
- intents/intent_monitor_v2          
- intents/pending_intents
- intents/intent_creation_monitor    
- intents/outgoing_intents           
- intents/start_activity

Each on of them hooks a subset of useful API calls which are relative to Android intents. 


