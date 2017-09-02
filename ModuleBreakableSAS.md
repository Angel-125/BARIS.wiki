            
ModuleBreakableSAS is designed to interface with ModuleSAS, ModuleReactionWheel, and ModuleQualityControl. When a part is declared broken, it disables the reaction wheel and sas, and when the part is declared fixed, it re-enables them again. Almost all of the functionality is internal; all the part config designer needs to do is make sure that ModuleBreakableSAS appears after ModuleSAS and ModuleReactionWheel, and ModuleQualityControl appears after ModuleBreakableSAS. In addition to the MTBF checks done over time, a quality check occurs whenever SAS is activate.
        
## Fields

### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### IsActive
Flag to indicate whether or not the part is active. It is based upon an event fired by BARISScenario. If set to true, then the part will be included in vessel reliability checks.
### isBroken
Field to indicate that the part is broken. Used to disable the module after loading a saved game.

