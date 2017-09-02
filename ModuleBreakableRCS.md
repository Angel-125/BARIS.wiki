            
ModuleBreakableRCS is designed to interface with ModuleRCS and ModuleQualityControl. When a part is declared broken, it disables the RCS, and when the part is declared fixed, it re-enables it again. Almost all of the functionality is internal; all the part config designer needs to do is make sure that ModuleBreakableRCS appears after ModuleRCS, and ModuleQualityControl appears after ModuleBreakableRCS. In addition to the MTBF checks done over time, a quality check occurs whenever the RCS is activated.
        
## Fields

### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### IsActive
Flag to indicate whether or not the part is active. It is based upon an event fired by BARISScenario. If set to true, then the part will be included in vessel reliability checks.
### isBroken
Field to indicate that the part is broken. Used to disable the module after loading a saved game.

