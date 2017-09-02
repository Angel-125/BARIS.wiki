            
This is a generic class to make it a bit easier to have breakable parts. It's functionality is a bit limited compared to dedicated breakable part modules but it handles a lot of the housekeeping chores for you. In a config file, ModuleGenericBreakable appears after the part modules it controls, but before ModuleQualityControl. It should look like: (modules to control) ModuleGenericBreakable ModuleQualityControl In addition to the MTBF checks done over time, a quality check can occur whenever RCS is activated, SAS is activated, or the throttle is set to zero or moved away from zero. Which checks to perform depend upon how ModuleGenericBreakable is set up.
        
## Fields

### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### checkQualityDuringRCSToggle
Perform quality checks if RCS is toggled on/off.
### checkQualityDuringSASToggle
Perform quality checks if SAS is toggled on/off.
### checkQualityDuringThrottling
Perform quality checks if the throttle is throttled up from zero or down to zero.
### modulesToDisable
List of part modules to disable during a quality check failure Separate multiple part modules using a semicolon.
### explodeOnCriticalFailure
Flag to indicate that part will explode upon critical failure.
### explodeTargetNumber
During a quality check (1-100), make the part explode if the quality roll is at or below this target number. Note: this will override explodeOnCriticalFailure
### RCSIsActive
Flag to indicate that RCS is active
### SASIsActive
Flag to indicate that SAS is active
### isBroken
Field to indicate that the part is broken. Used to disable the module after loading a saved game.

