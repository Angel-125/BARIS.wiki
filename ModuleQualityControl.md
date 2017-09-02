            
ModuleQualityControl is the heart of the quality check system for parts. It keeps track of the quality state of the part, the mean time between failures (MTBF), the broken/fixed state of the part, and other parameters. It is the controller that breakable part modules rely upon to tell them of the current state of the part. It interfaces with BARISScenario and relies upon the scenario object for timekeeping events and useful utilities. In a config file, ModuleQualityControl appears after all breakable part modules and the part modules that they control. A part config should only have one ModuleQualityControl.
        
## Fields

### guiVisible
Determines whether or not to show the GUI; some mods like to have their own displays.
### quality
From 0 to 100, how reliable is the part? Low values mean the part is prone to breaking. This is the original quality of the part.
### qualityCap
No mater what bonuses are applied, the part's maximum quality cannot exceed the cap. If > -1 then this cap will be applied. Otherwise the QualityCap from BARISSettings will be used.
### mtbfCap
No mater what bonuses are applied, the part's maximum MTBF cannot exceed the cap. If > -1 then this cap will be applied. Otherwise the MTBFCap from BARISScenario will be used.
### integrationBonus
Parts benefit from spending time in a vehicle integration facility. The more time spent/more money spent, the greater the bonus.
### flightExperienceBonus
Parts benefit from flight experience. The more times that a part successfully makes its quality check during staging, the more flight experience parts of this type gains.
### qualityUnits
Friendly MTBF display units used with GetInfo.
### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### currentQuality
Current quality level. When currentQuality == 0, the part is Broken. When repairs are complete, currentQuality will be restored to quality.
### mtbf
Measured in hours, mean time between failures. This value represent the maximum possible mean time between failures. It degrades over time when you perform repairs.
### currentMTBF
Current mtbf, in hours. During this time, the part is unlikely to break unless you roll a critical failure. Once this time expires, a failure result will reduce part quality, and a critical failure will automatically break the part. A critical success will prevent the next failure or critical failure.
### mtbfRepairMultiplier
When a part is repaired, multiply mtbf by this multiplier to get how many hours can elapse before the part starts to break down again.
### repairCount
How many times has the part been repaired? The greater the number, the lesser the maximum possible quality.
### maintenanceEmailSent
When a part runs out of currentMTBF, then an in-game email gets sent. This flag lets us know we already sent the mail.
### maintenanceSkill
Skill used to perform maintenance and to perform a saving throw when a part fails its quality check. A successful maintenance check will improve the quality of the part, improving its chances of not breaking once currentMTBF has run out. For the saving throw, the highest ranking kerbal aboard with this skill can attempt to avert disaster.
### minimumSkillLevel
Minimum skill level needed to maintain or repair the part.
### maintenanceResource
Resource used to perform repairs and preventative maintenance on the part.
### maintenanceMassPercent
Specifies what percentage of the part's dry mass is required in order to perform maintenance. The number of units of repair resource required depends upon this value.
### repairMassPercent
Specifies what percentage of the part's dry mass is required in order to repair a broken part. The number of units of repair resource required depends upon this value. Defaults to 10%
### isBrokenOnStart
Field that indicates whether or not to delcare the part broken upon start of the part module. This is set to true when an unloaded vessel fails a quality check.
### breakableModuleCount
The number of breakable modules in the part. Mostly used during vessel reliability checks to make sure we don't cause the part to break too many times.
### monitorConverters
For game performance reasons, it's better to derive a converter from ModuleBreakableConverter, ModleBreakableHarvester, or ModuleBreakableAsteroidDrill. That's not always possible. As an alternative, set monitorConverters to true, and quality control will actively poll any converters/drills on the part for their status and prevent them from being used until they're repaired. You will take a performance hit with this method, but it's better than nothing.
### recordedFlightLog
Flag to indicate that we've recorded our successful staging event check in the flight log.
### isActivated
Flag to indicate that one or more breakable part modules is activated.
### lastQualityCheck
Result of last quality check.
### breakableParts
List of breakable part modules.
## Properties

### MaxMTBF
A property that returns the maximum MTBF of the part.
### MaxQuality
A property that contains the maximum quality of the part.
### IsBroken
A flag that indicates whether or not the part is broken.
## Methods


### RepairPart
This event repairs the part after it has been declared broken. To successfully repair the part, the vessel must have sufficient resources and the mechanic must have the correct repair skill. Additionally, the mechanic must have the minimum skill level. This event is always available to an astronaut on EVA, but it might not be available to kerbals inside the vessel depending upon the difficulty settings. Regardless, the repair button won't be available until a part has been declared broken.

### PerformMaintenance
Only available when a part needs maintenance, the event enables astronauts to perform maintenance on the part. The maintenance button isn't available until the part has run out of MTBF. In order to perform maintenance, the vessel must have sufficient resources, and the astronaut must have sufficient skill (both the required skill and required rank). The event button is always available to astronauts on EVA but might not be available to kerbals inside the vessel depending upon difficulty settings.

### PerformQualityCheck
Instructs the part module to perform a quality check immediately and drive the current state. Typically this check happens each time a converter or drill or other breakable part begins operation.

### DeclarePartBroken
This event declares the part broken. When that occurs, its quality is set to 0, a player message is sent and logged, the part is highlighted in red, and at least one of the breakable part modules will be selected and informed that the part modules under its control are broken. It will also fire the onPartBroken event.

### DeclarePartFixed
This event declares the part fixed. When that occurs, the part's maximum quality will be restored with the number of times it's been repaired accounted for. Additionally, its current quality will be restored to the maximum possible. If parts wear out, then the maximum possible MTBF will be reduced somewhat, and its current MTBF restored. Finally, the part's highlight color is restored, a player message is sent and logged, and the onPartFixed event is fired.

### UpdateActivationState
When one of the breakable part modules experiences a state change, it should call this method to ensure that ModuleQualityControl properly keeps track of activation state. Only parts that are activated are considered during vessel reliability checks. Some breakable modules, like fuel tanks, are always active, and others like breakble RCS modules are only active when the game's RCS is active. Since parts can have more than one breakable part module, if any one of is active, then the part is considered active and can be considered during vessel reliability checks.

### BreakAPartModule
Parts can have more than one breakable part module. When a part breaks during vessel reliability checks, one or more part modules are declared broken. A part can be broken many times until it runs out of breakable part modules.

### UpdateQualityDisplay(System.String)
Generally called when one of the breakble part modules is declared broken, this method provides a way to update the user-friendly condition display.
> #### Parameters
> **displayString:** 


### GetMaxQuality
This method return the maximum possible quality that the part can have. It is based upon its base quality, the integration bonus, the flight experience, and the quality cap.
> #### Return value
> An integer value between 0 and the quality cap (which can be up to 100)

### UpdateQualityState(WildBlueIndustries.QualityCheckResult,System.Boolean)
This method drives the state machine in ModuleQualityControl. How the state machine responds depends upon the quality result and whether or not the state is driven by a staging event.
> #### Parameters
> **qualityResult:** The QualityCheckResult to process

> **isStagingEvent:** A bool value indicating whether or not to process the quality result is a staging event.


### UpdateFlightLog
This method updates the flight log for the part's type. It is called when a part successfully makes its quality check during a staging event. The flight experience gained won't affect the existing part; it is only applied to new parts. A part can only update the flight log once; subsequent calls to this method do nothing.

### DecrementMTBF(System.Double)
This method decrements the part's mean time between failure (MTBF). If the MTBF drops to 0, then the part might become broken on subsequent quality checks if its quality drops to 0. If the MTBF drops to 0, then astronauts may perform maintenance on the part to temporarily restore its quality.
> #### Parameters
> **amount:** A double with the amount of MTBF to decrement.


### DecrementQuality(System.Int32)
This method decrements the part's current quality rating. If it drops to 0, then the part is declared broken.
> #### Parameters
> **amount:** An integer with the amount of quality to decrement.


### PerformQualityMaintCriticalFail
This method declares a critical failure during a maintenance check. It's provided for diagnostic purposes. A critically failed maintenance check will drop the quality a bit. If it drops to 0, then the part is declared broken.

### PerformQualityMaintSuccess
This method declares the maintenance check a success. It is provided fo diagnosic purposes. A successful maintenance check will temporarily improve the part's quality (which can drop again due to failed quality checks).

### SendMaintenanceEmail
This method sends the maintenance email that is sent out when a part's MTBF drops to 0. It is provided for diagnostic purposes.

### SendPartBrokenEmail
This method sends the repair request email that gets sent out when a part's quality drops to 0. It is provided for diagnostic purposes.

### SetupGUI(System.Boolean)
This method hides or shows the GUI buttons depending upon the isVisible flag.
> #### Parameters
> **isVisible:** True if the GUI should be shown, false if not.


### GetRepairCost
Calculates the repair cost in units of resource required to maintain or repair the part. This method is used for display messages.
> #### Return value
> A string representation of the required repair units.

### GetRepairUnits
Calculates the repair cost in units of resource required to maintain or repair the part.
> #### Return value
> A double representating of the required repair units.

### SetMarkedForDeath(System.Boolean)
Given the way that KSP works, when you decouple parts, the decoupled parts become a new vessel. We want to cover the situations where a launch abort separates parts and the situation where it doesn't. Hence, we mark a part for death, and let it handle the vessel destruction. If the marked part is on a separate vessel than the active one, great! We get good explosions. If not, the active vessel is destroyed.
> #### Parameters
> **isMarkedForDeath:** A bool indicating whether or not the part is marked for death.


