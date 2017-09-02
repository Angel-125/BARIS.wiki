            
The BARISScenario handles all the bookeeping and timekeeping for BARIS. Its public methods handle a variety of tasks including quality checks, reporting results, keeping track of when RCS, SAS throttle, and other conditions change, and a variety of other tasks.
        
## Fields

### showDebug
This field is a flag to indicate if BARIS should be running in debug mode or not. If it is, BARIS will write a number of entries to the KSP logs and provide several debug buttons for testing purposes.
### Instance
The instance variable of the BARISScenario.
### Level1BayCount
Maximum bays allowed for a level 1 facility.
### Level2BayCount
Maximum bays allowed for a level 2 facility.
### Level3BayCount
Maximum bays allowed for a level 3 facility.
### DefaultFlightBonus
If launches can't fail, then there's no way for them to gain flight experience. For this case, Assign a default flight bonus.
### Level1IntegrationCap
Maximum per-part integration bonus that can be obtained during vehicle integration. The cap represents a level 1 building.
### Level2IntegrationCap
Maximum per-part integration bonus that can be obtained during vehicle integration. The cap represents a level 2 building.
### Level3IntegrationCap
Maximum per-part integration bonus that can be obtained during vehicle integration. The cap represents a level 3 building.
### MaxHighBays
Maximum number of VAB High Bays allowed.
### MaxHangarBays
Maximum number of SPH Hangar Bays allowed.
### MaxWorkersPerBay
Maximum number of workers allowed per High Bay/Hangar Bay
### MaxWorkersPerFacility
Maximum number of workers allowed per VAB/SPH. This assumes that the facility has been fully upgraded.
### MinWorkersPerFacility
Minimum number of workers allowed per VAB/SPH. This assumes that the facility hasn't been upgraded.
### DaysPerPayroll
How many days to wait before deducting the payroll from existing Funds.
### PayrollPerWorker
The cost in funds per worker. It is payed every DaysPerPayroll
### PayrollPerAstronaut
The cost in funds per astronaut. It is payed every DaysPerPayroll.
### editorBayItems
A collection of EditorBayItem objects, which represent the integration progress of a particular vessel awaiting launch.
### launchedVesselBay
The EditorBayItem containing the last vessel that was launched. Used primarily when the player reverts to the editor.
### MaxFlightsPerQualityBonus
Maximum number of flights per quality bonus.
### ReputationCostModifier
Max discount/surcharge to apply based upon reputation.
### highlightTimeInterval
How long to highlight the part when it is broken. After this time, the normal mouseover will highlight the part.
### lastUpdateTime
Last time the scenario was updated. Used for hourly quality checks.
### FlightCreatedIntegrationBonus
Default integration bonus for when a part is created in the field.
### MTBFPerQualityBonus
How many hours to add to a part's MTBF rating per point of flight experience that it gains to quality. Ex: A part has 10 flights, and parts gain 1 point of quality every 5 flights. If MTBFPerQualityBonus is 30, then the part gains (10/5) * 30 = 60 additional MTBF hours.
### MTBFCap
The maximum number of MTBF hours that a part can have. Default equates to two kerbal-years.
### BaseFacilityBonus
Bonus provided for Facilities. Assumes facility is fully upgraded.
### QualityCheckIntervalKerbin
How many seconds must elapse before performing a quality check. Kerbin Time
### QualityCheckIntervalEarth
How many seconds must elapse before performing a quality check. Earth TIme
### QualityCheckFailLoss
Quality Penalty for failing a quality check when out of MTBF
### QualityLossPerRepairs
Quality lossed when the part is repaired.
### WearAndTearTargetNumber
Possibility of losing quality after a successful quality check when the part is out of mtbf. Roll range is 1-100.
### WearAndTearQualityLoss
How much quality to lose if the wear and tear check fails
### MaintenanceQualityImprovement
How much of quality improves by during maintenance checks
### QualityPerSkillPoint
How many quality points do you get per skill point
### CriticalFailRoll
Critical fail target number
### MaxRangeForCritalFailDoubleCheck
When a critical failure must be double-checked, the die roll can range from 1 and N.
### CriticalSuccessRoll
Critical success target number
### HighTimewarpIndex
Timewarp threshold at which we start skipping checks (helps with game performance)
### MaxSkippedChecks
Maximum number of checks we can skip before we make a reliability check regardless of high timewarp.
### MinimumCyclePenalty
Minimum penalty for skipping a reliability check due to high timewarp
### MissedCyclePenalty
Penalty per skipped reliability check due to high timewarp
## Methods


### PlayCard(WildBlueIndustries.BARISEventCard)
Plays an event card that's been drawn from the deck. This is exposed for debugging purposes.
> #### Parameters
> **eventCard:** A BARISEventCard to play.


### UpdateEditorBayFlightBonuses
Tells all editor bays to recalcuate their flight bonuses.

### UpdateBuildTime
Loops through all the editor bays and updates their base quality values by the number of workers performing the vehicle integration.

### PayWorkers
Immediately pays workers for one standard pay period. This is exposed for diagnostic purposes.

### GetIntegrationCap(System.Boolean)
Returns the maximum number of quality points allowed per part for the current level of the facility. These quality points are added to a part's quality rating along with the part type's flight experience to give the part's overall quality rating.
> #### Parameters
> **isVAB:** True if the request is for the VAB, false if it's for the SPH.

> #### Return value
> An int containing number of high bays that the facility support.

### GetWorkersWorking(System.Boolean)
Returns the number of workers engaged in a vehicle integration.
> #### Parameters
> **isVAB:** True if the request is for VAB workers, false if the request is for SPH workers.

> #### Return value
> An Int containing the number of workers currently engaged in an integration project.

### GetMaxAvailableWorkers(System.Boolean)
Returns the maximum total number of workers allowed for the facility's current upgrade level.
> #### Parameters
> **isVAB:** True if the request is for VAB workers, false if the request is for SPH workers.

> #### Return value
> An Int containing the maximum number of allowed for the facility's current ugprade level.

### SetAvailableWorkers(System.Int32,System.Boolean)
Sets the current number of workers that aren't assigned to a project. The value cannot exceed the maximum number of workers allowed for the facility's upgrade level.
> #### Parameters
> **availableWorkers:** The new available number of workers.

> **isVAB:** True if the request is for VAB workers, false if the request is for SPH workers.


### ReturnWorkers(WildBlueIndustries.EditorBayItem)
Returns the workers that are currently engaged in a vehicle integration project.
> #### Parameters
> **bayItem:** The EditorBayItem to raid for workers.


### GetAvailableWorkers(System.Boolean)
Returns the current number of workers that aren't assigned to a project.
> #### Parameters
> **isVAB:** True if the request is for VAB workers, false if the request is for SPH workers.

> #### Return value
> An integer containing the number of available workers.

### GetBuildsInProgress(System.Boolean)
Returns a list of EditorBayItem objects that have an ongoing vehicle integration effort.
> #### Parameters
> **isVAB:** True if the request is for VAB editor bays, false if the request is for SPH editor bays.

> #### Return value
> A list of EditorBayItem objects that have a vehicle integration effort in progress.

### GetMaxBays(System.Boolean)
Returns the maximum number of High Bays/Hangar Bays allowed for the current upgrade level of the facility. The number of bays actually in use depends upon whether or not the player has purchased the bay.
> #### Parameters
> **isVAB:** True if the request is for the VAB, false if it's for the SPH.

> #### Return value
> An int containing the maximum number of bays allowed.

### TranferBayToRevertList(WildBlueIndustries.EditorBayItem)
Transfers an editor bay from the active list to the flight revert list. This list is used when you revert a flight back to the VAB/SPH.
> #### Parameters
> **bayItem:** The EditorBayItem to remove.


### ClearRevertList
Clears the editor bays from the revert list. This is typically done when A vessel was created or loaded, but not from one of the editor bays.

### RemoveEditorBay(WildBlueIndustries.EditorBayItem)
Removes an EditorBayItem from the list. Typically this is done when the player cancels a vehicle integration.
> #### Parameters
> **bayItem:** The EditorBayItem to remove.


### AddEditorBay(System.Boolean,System.Int32)
Creates a new EditorBayItem with the specified ID and isVAB flag.
> #### Parameters
> **isVAB:** True if the editor bay comes from the VAB, false if it comes from the SPH.

> **bayID:** ID number of the editor bay.

> #### Return value
> An EditorBayItem containing information about the vessel undergoing integration.

### GetEditorBay(System.Boolean,System.Int32)
Returns the EditorBayItem with the specified ID and isVAB flag.
> #### Parameters
> **isVAB:** True if the editor bay comes from the VAB, false if it comes from the SPH.

> **bayID:** ID number of the editor bay.

> #### Return value
> An EditorBayItem containing information about the vessel undergoing integration.

### SetEditorBay(WildBlueIndustries.EditorBayItem)
Saves the EditorBayItem into the database.
> #### Parameters
> **bayItem:** An EditorBayItem containing information about the vessel undergoing integration.


### PlayProblemSoundReversed
Plays the "Houston we've had a problem" sound in reverse.

### PlayProblemSound
Plays the "Houston we've had a problem" sound.

### PlayThemeSong
Plays the BARIS theme song by Brian Langsbard

### GetAstronautFacilityBonus
Retrieves the bonus gained based upon the astronaut facility's level
> #### Return value
> The bonus applied to quality checks for the astronaut complex

### GetFacilityBonus
Retrieves the bonus gained based upon the highest facility level amongst the VAB and SPH.
> #### Return value
> The best bonus for the VAB/SPH level; used in quality checks.

### ClearFlightExperienceLog
Removes all flight experience entries.

### RecordFlightExperience(Part,System.Int32)
Records a successful flight by the supplied part. Success in this case is defined by the part making its quality check during a staging event. Flight experience is applied to the quality check.
> #### Parameters
> **part:** The part that has gained flight experience


### GetFlightBonus(Part)
Returns the experience bonus of the part. This bonus is applied during quality checks.
> #### Parameters
> **part:** The part to check for flight experience.

> #### Return value
> The experience bonus gained by the part.

### GetFlightBonus(System.String)
Returns the experience bonus of the part. This bonus is applied during quality checks.
> #### Parameters
> **partTitle:** A string containing the title of the part.

> #### Return value
> The experience bonus gained by the part.

### GetFlightBonus(System.Int32)
Returns the experience bonus calculated from the number of flights. This bonus is applied during quality checks.
> #### Parameters
> **numberOfFlights:** An integeger containing the number of flights to compute the bonus for.

> #### Return value
> An integer representing the experience bonus.

### GetFlightCount(System.String)
Returns the number of flights that a part type has successfully flown.
> #### Parameters
> **partTitle:** A string containing the title of the part.

> #### Return value
> An integer with the number of flights that the part type has flown successfully.

### ModifyPartQuality(Vessel,System.Int32)
This is a diagnostics method that's used to modify the part's quality. The part cannot exceed the quality cap. The modifier is applied to every breakable part in the vessel.
> #### Parameters
> **vessel:** The vessel to apply the modifier to.

> **qualityModifier:** The value that will increase or decrease a part's quality rating.


### ZeroPartQuality(Vessel)
This diagnostic method is used to set the quality rating on each breakable part in the vessel to zero.
> #### Parameters
> **vessel:** The vessel whose breakable parts will be set to zero.


### ZeroPartMTBF(Vessel)
This diagnostic method is used to set the Mean Time Between Failure (MTBF) to zero. All breakable parts will have its MTBF set to zero.
> #### Parameters
> **vessel:** The vessel whose breakable parts will have their MTBF set to zero.


### FixAllParts(Vessel)
This diagnostic method is used to fix all breakable parts in the vessel. Thier quality ratings will be restored as will their MTBF ratings.
> #### Parameters
> **vessel:** The vessel whose breakable parts will be fixed.


### GetBreakableParts(Vessel)
Retrieves all the breakable parts in the vessel.
> #### Parameters
> **vessel:** The vessel to search for breakable parts.

> #### Return value
> A list of breakable parts and the breakable modules.

### GetConditionSummary(System.Double,System.Double,System.Int32,System.Int32)
Returns a user-friendly string representing the condition of the breakable part.
> #### Parameters
> **currentMTBF:** Current MTBF of the breakable part.

> **maxMTBF:** Maximum possible MTBF of the breakable part.

> **quality:** Current quality of the breakable part.

> **maxQuality:** Maximum possible quality of the breakable part.

> #### Return value
> A string representing the condition of the breakable part.

### PerformReliabilityChecks(System.Int32)
Performs the reliability checks for the loaded and unloaded vessels. Typically this is automatically every few hours.
> #### Parameters
> **timewarpPenalty:** If reliability checks were skipped due to high timewarp, then the checks can incur a penalty. This is the penalty to apply.


### PerformQualityCheck(System.Int32,System.Int32,System.Int32,System.Boolean)
Performs a quality check based upon the quality target number, the ranking astronaut's skill, and any timewarp penalty. The quality check does not decide what to do with the result; it just makes the check and reports the results.
> #### Parameters
> **quality:** The base target number to perform the quality check against.

> **skillRank:** A value between 0 and 5, the skill rank of the highest ranking kerbal.

> **timewarpPenalty:** The penalty to apply due to quality checks skipped due to high timewarp.

> **doubleCheckCriticalFailures:** Flag to double-check that there is a critical failure.

> #### Return value
> A QualityCheckResult containing the results of te quality check.

### PerformQualityCheck(Vessel,System.Int32,System.String,System.Boolean)
Performs a quality check based upon the quality target number, the ranking astronaut's skill, and any timewarp penalty. The quality check does not decide what to do with the result; it just makes the check and reports the results.
> #### Parameters
> **vessel:** The vessel to perform the quality check against.

> **quality:** The base target number aginst which to perform the quality check.

> **skillName:** The name of the skill to find a ranking astronaut with that might offer a bonus. Examples include repairSKill and ScienceSkill.

> **doubleCheckCriticalFailures:** Flag to double-check that there is a critical failure.

> #### Return value
> A QualityCheckResult containing the results of the quality check.

### GetHighestRank(Vessel,System.String,ProtoCrewMember@)
Returns the highest ranking astronaut in the vessel that has the required skill.
> #### Parameters
> **vessel:** The vessel to check for the highest ranking kerbal.

> **skillName:** The name of the skill to look for. Examples include RepairSkill and ScienceSkill.

> **astronaut:** The astronaut that has the highest ranking skill.

> #### Return value
> The skill rank rating of the highest ranking astronaut (if any)

### LogPlayerMessage(System.String)
Logs the player message. In flight, the message is also added to the flight log.
> #### Parameters
> **message:** A string containing the message to log.


