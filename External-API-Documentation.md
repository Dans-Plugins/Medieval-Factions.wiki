# Download
The API is available in v4.2.2-alpha-2, which can be downloaded [here](https://github.com/dmccoystephenson/Medieval-Factions/releases/tag/v4.2.2-alpha-2).

# Adding the JAR to a Maven project in IntelliJ
1) Copy the JAR into the root folder of your project.
2) Add this to your pom.xml in the dependencies section:
>
    <dependency>
      <groupId>dansplugins</groupId>
      <artifactId>Medieval-Factions</artifactId>
      <version>(version)</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/Medieval-Factions-(version).jar</systemPath>
    </dependency>
3) Add the JAR as a module in File --> Project Structure --> Modules.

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