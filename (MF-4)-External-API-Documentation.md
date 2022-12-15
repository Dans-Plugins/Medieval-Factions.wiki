# Download
The API is available in v4.3, which can be downloaded [here](https://github.com/dmccoystephenson/Medieval-Factions/releases/tag/v4.3).

# Adding the JAR to a Maven project in IntelliJ
1) Copy the JAR into a folder in your project.
2) Add this to your pom.xml in the dependencies section:
>
    <dependency>
      <groupId>dansplugins</groupId>
      <artifactId>Medieval-Factions</artifactId>
      <version>(version)</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/(path-to-JAR)/Medieval-Factions-(version).jar</systemPath>
    </dependency>

![](https://i.imgur.com/9VFIWRH.png)

3) Add the JAR as a module in File --> Project Structure --> Modules.

![](https://i.imgur.com/VJL9qcZ.png)

# Location
The location of the primary class for the API is "src/main/java/dansplugins/factionsystem/externalapi/MedievalFactionsAPI.java".

# Classes
## General
- MedievalFactionsAPI
- MF_Faction

## Events
- FactionClaimEvent
- FactionCreateEvent
- FactionDisbandEvent
- FactionJoinEvent
- FactionKickEvent
- FactionLeaveEvent
- FactionRenameEvent
- FactionWarEndEvent
- FactionWarStartEvent

# Projects Using the External API
1) [Fiefs](https://github.com/dmccoystephenson/Fiefs)
2) [Currencies](https://github.com/dmccoystephenson/Currencies)

# Integrator Class
When using this API, I have preferred to use an integrator class to check if the API is available and to get the API itself. [Here](https://github.com/dmccoystephenson/Currencies/blob/main/src/main/java/dansplugins/currencies/MedievalFactionsIntegrator.java) is an example of one such class. Feel free to use this in your own projects