Auszug aus [FAQ: Wie schreibt man ein Plugin?](https://volumio.github.io/docs/Plugin_System/Writing_A_Plugin.html)

1. Mit Putty mit Volumio verbinden 
2. Folgende Befehle ausführen:   
  2.1 `volumio plugin init` 
es erscheint folgender Text:  
_"Welcome to the Volumio Plugin Creator!_
_You have to decide which category your plugin belongs to, then you have to select a name for it, leave us the rest ;)_
_Warning: make meaningful choices, you cannot change them later!_
_Creating a new plugin_
_? volumio plugins folder non existent, please type your github username"_  
  2.2 Nachdem der Name deines Github Accounts eingegeben wurde, wird das Verzeichnis geclont. Um das Verzeichnis zu clonen muss man auf seinem Account das volumio-plugin repo geforket haben. Danach nochmals den Befehl `volumio plugin init` ausführen.  
  2.3 Wähle die Kategorie deines Plugins, dessen Namen, deinen Namen und beschreibe dein Plugin kurz. Der angezeigte Text lautet in unserem Beispiel so:  
volumio plugin init
_Welcome to the Volumio Plugin Creator!_
_You have to decide which category your plugin belongs to, then you have to select a name for it, leave us the rest ;)_
_Warning: make meaningful choices, you cannot change them later!_
_Creating a new plugin_
_? Please select the Plugin Category system_controller_
_? Please insert a name for your plugin pir_sensor_plugin_
_NAME: pir_sensor_plugin CATEGORY: system_controller_
_Copying sample files_
_? Please insert your name zer4x_
_? Insert a brief description of your plugin (100 chars) connected Pir Sensor sho_
_uld register passing people_
_Installing dependencies locally_
_npm notice created a lockfile as package-lock.json. You should commit this file._
_npm WARN pir_sensor_plugin@1.0.0 No repository field._
_Congratulation, your plugin has been succesfully created!_
_You can find it in: /home/volumio/volumio-plugins/plugins/system_controller/pir_sensor_plugin_   

3. Möchtest du dein Plugin nun publishen (auf git hochladen), musst du erst in den Ordner deines Plugins navigieren (siehe 2.3). Navigiere in den Ordner mittels: `cd /home/volumio/volumio-plugins/plugins/system_controller/pir_sensor_plugin`. Gib nun `volumio plugin publish`.
Du kannst nun Details anpassen wie die Versionsnummer und eine Beschreibung was das Plugin kann (1000 Zeichen). Falls noch nicht geschehen wirst du dazu aufgefordert, dich mit deinen Git Logindaten anzumelden. In diesem Fall erscheint folgender Text:  
_*** Please tell me who you are._
_Run_
  _git config --global user.email "you@example.com"_
  _git config --global user.name "Your Name"_
_to set your account's default identity._  
Befolge die Anweisungen und führe danach erneut `volumio plugin publish` aus. 
Das Plugin ist nun in deinem Git Repository erreichbar (unter dem gh-pages branch). 


