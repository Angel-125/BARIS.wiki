            
The BARISLaunchFailManager handles all the housekeeping and rule application that occur during staging events. Whenever a stage is activted, it makes a quality check against the vessel's reliability. This check is known as a reliability check. Astronauts and event cards can affect the outcome, but a failed check will cause one or more breakable parts in the stage to fail. This happens regardless of their current MTBF values. If the reliability check ends with a critical failure, then the vessel will be destroyed. Fortunately, astronauts have the opportunity to bail out of the doomed vessel if it's been designed with a launch escape system and/or escape pods. The crew will make an escape check (pilots have the best chance of succeeding) and if successful, they crew escapes the doomed vessel before it explodes. If not...
        
## Fields

### Instance
The instance of the launch failure manager
### MaxStagingCheckTime
Max number of seconds to wait until performing a staging reliability check
### MinOrbitFailTime
Minimum number of minutes to wait to check for a launch failure. This check is made once per launch. If the vessel attains orbit before the launch check timer goes off, then somthing might break.
### MaxOrbitFailTime
Maximum number of minutes to wait to check for a launch failure. This check is made once per launch. If the vessel attains orbit before the launch check timer goes off, then somthing might break.
### criticalFailureAverted
When a staging event experiences critical failure, the onStagingCriticalFailure event is fired. That gives mods a chance to avert the critical failure. To do so, set criticalFailureAverted to true.
### escapeCheckSkill
Skill required to initiate the launch abort system during a critically failed reliability check.
### launchEscapeBase
Base chance to trigger the launch abort system The default is a 45% chance, not including modifiers.
### VesselDestructionDelay
How many seconds to wait until causing total vessel destruction. This applies to staging events where there is a catastrophic failure.
### vehicleNotIntegrated
This flag indicates whether or not the vessel that's about to launch has been integrated. If it hasn't then the player will receive a warning message.
## Methods


### CheckYoStaging
This method performs the staging reliability check. If successful, then all parts in the stage may contribute to their type of part's flight experience. If it fails, then one or more parts in the stage may fail regardless of their MTBF rating. If it critically fails, the vessel blows up.

