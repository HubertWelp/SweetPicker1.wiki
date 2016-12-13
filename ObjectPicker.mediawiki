=NAO mit ROS=

==Ansprechpartner==

[https://github.com/MSemelka Michael]

[https://github.com/DanielSzczebiot Daniel]

==References==

[https://github.com/ros-naoqi/nao_virtual ROS-NAOqi Repo]

==Allgemeines zum Aufgabengebiet ROS==

;Bedienoberfläche
# ROS = Robot Operating Sytem
#* Freie Bibliothek zum Programmieren von Robotern
#* herausgebracht 2007 von Willow Garage
#* agiert auf Linux (Trusty 14.04)
#* OpenSource
#* hauptsächlich in C++ und Python geschrieben
# Gazebo
#* Simulationsprogramm für die Turtle und Testbereih vor den NAO

;Aufgaben im Allgemeinen 
* Aufsetzen des Linux Systems sowie ROS und Gazebo
* Installation und bedienen der Turtel in Gazebo
* Übertragen von Turtlebot auf den NAO
* Programm für Verarbeitung der Information des MQTT
* Übertragen der Information in Bewegungsablauf des Turtlebot
* Übertragen der Turtlebot auf den NAO

;Grundkonzept der Arbeitsweise von ROS
[[https://github.com/bjoekeldude/SweetPicker/blob/master/Dokumentation/NAO%20ROS%20Struc.JPG]]

==Installation der Arbeitsoberfläche==

System Setup : I7-4790 | GTX770 | 16GB RAM <br \>
Betriebssystem : Windows <br \>
Downloads : [https://www.virtualbox.org/wiki/Downloads VirtualBox 5.1.6], [http://releases.ubuntu.com/14.04/ Ubuntu-14.04.5-Desktop-I386.iso]

===Instalation von Trusty 14.04.5 in VM===

;Installation von VirtualBox 5.1.6
Ausführen der heruntergeladenen .exe und Istallationsanweisungen folgen.
''Dauer in etwa 5min.''

;Setup von Trusty über VirtualBox
# Druckfläche mit Neu klicken
# Wählen von Betriebssystem
#* Name frei wählbar
#* Typ : Linux
#* Version : Ubuntu (64-Bit)
# Speicher größe wählen (4GB RAM)
# Festplatte erzeugen wählen
# Dateityp der Festplatte (VDI)
# Größe der zugewiesenen Kapazität
#* feste Größe | 25 GB
# Laufwerkt starten
# Pfad für Ubuntu-14.04.5-Desktop-I386.iso angeben.
# Booten und standert Setup für das Betriebssystem durchführen.
#* Weitere Updates Ablehnen
''Dauer in etwa 30 min.''

===Installation von ROS===

# Öffnen von Terminal (In der Suchleiste, in der oberen linken Ecke zu finden)
# Integrieren von ROS Indigo source.list (Bibliothek)
#* Läuft unter Trusty 14.04
##<code>sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/source.list.d/ros-latest.list'</code> <br \>
##* [sudo] password for "Nutzer" festlegen [Admin-PW]
# Schlüssel einrichten
##<code>sudo apt-keys adv --keyserver hkp://pool.sks_keyservers.net --recv-key 0xB01FA116</code> <br \>
# Installation mit Update befehl über Keyservers
##<code>sudo apt-get update</code> <br \>
##* Dibain Package Update / auf aktuelle Version prüfen
##* nach Update der Instalations Datein insta. starten
##<code>sudo apt-get install ros-indigo-desktop-full</code> <br \>
# Einbinden von ROSdep
#* hilfe zum einbinden und compilen von Subprogrammen
##<code>sudo rosdep init</code> <br \>
##* Wenn error
##<code>rosdep update</code> <br \>
# ROS befehle für weitere Shell vergebe
##<code>source /opt/ros/indigo/setup.bash</code> <br \>
##* Bei jeder neuen Shell
##<code>vim ~/.bashrc</code> <br \>
##* Einfügen von "source /opt/ros/indigo/setup.bash"
##<code>source ~/.bashrc</code> <br \>
# Einbinden von Python 
##<code>sudo apt-get install python-rosinstall</code> <br \>
##* Password geschützt
# Kommentar Line Tool (Catkin) installieren
##<code>sudo apt-get install python-catkin-tools</code>
''Dauer in etwa 1 1/4std.''

===Installation weitere Gazebo sowie Models===

====Installation Gazebo====

# Einzeiler zur installation
#* <code>curl -ssL http://get.gazbosim.org | sh</code>
# Run
#* <code>gazebo</code>

====Installation von Turtlebot====

# Ubuntu Package Installieren für Turtlebot
#*<code>sudo apt-get install ros-indigo-turtlebot ros-indigo-turtlebot-apps ros-indigo-turtlebot-inter actions ros-indigo-turtlebot-simulator ros-indigo-kobuki-ftdi ros-indigo-rocon-remocon ros-indigo-rocon-qt-library ros-indigo-ar-track-alvar-msgs</code>
# Turtlebot starten in Gazebo (Freie Welt)
#*<code>roslaunch turtlebot_gazebo turtlebot_world.launch</code>
# Turtlebot Steuerungs Konfig laden
#*<code>roslaunch turtlebot_teleop keyboard_teleop.launch</code>
''Dauer in etwa 10min.''

====Installation von NOA====

[https://github.com/ros-naoqi/nao_virtual/blob/master/nao_gazebo_plugin/README.rst Instal Guide]
[http://fburian.de/allgemein/hohere-auflosungen-ubuntukubuntu-unter-virtualbox.htm]

=NAO mit Python=