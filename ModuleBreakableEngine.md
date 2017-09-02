            
ModuleBreakableEngine is designed to interface between ModuleEngines/ModuleEnginesFX and ModuleQualityControl. It handles the results of a quality check, such as generating a failure mode for the engine, and restoring proper engine functionality when the part is repaired. In the config file, ModuleBreakableEngine must appear after ModuleEngines/ModuleEnginesFX and before ModuleQualityControl. Most of the functionality is handled internally, but there are some exposed properties and methods that are available for diagnostic purposes. In addition to regular MTBF checks done over time, the engine performs a quality check when the throttle is set to zero or moved away from zero.
        
## Fields

### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### failureThrustPercent
In a low thrust failure mode, this field stores what percentage of thrust the engine should be.
### isStuckOn
This flag indicates that the engine is stuck in the on position and can't be shut off.
### failureModeID
This is the ID code of the failure mode.
### wasRunning
This flag indicates whether or not the engine was running during the previous check.
## Properties

### EngineIsRunning
This property determines whether or not the engine is running.
## Methods


### GenerateFailureMode
This diagnostic method is used to generate a random engine failure regardless of the part's current quality rating.

### ApplyFailureMode(WildBlueIndustries.BARRISEngineFailureModes)
This method is used to apply a particular failure mode. Mostly it's used internally, but it's exposed as a public method for diagnistic purposes.
> #### Parameters
> **mode:** A BARISEngineFailureModes enumerator containing the failure mode to process.


### EngineStuckOn
This diagnostic method is used to force an engine to stay on. It only applies to engines that can be shut off to begin with.

### ShutdownEngine
This diagnostics method shuts an engine off and removes its ability to be restarted again.

### ExplodeEngine
This diagnostics method causes the engine to explode. Typically this only happens in extreme cases (critical failure of the quality check)

