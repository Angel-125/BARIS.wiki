            
ModuleBreakableFuelTank is designed to interface with ModuleQualityControl. When a part is declared broken, it leaks the resources contained in the part, and when the part is declared fixed, it fixes the leak. Almost all of the functionality is internal; all the part config designer needs to do is make sure that ModuleBreakableFuelTank appears before ModuleQualityControl.
        
## Fields

### qualityCheckSkill
What skill to use when performing the quality check. This is not always the same skill required to repair or maintain the part.
### leakedUnitsPerSec
When the part is declared broken, this field indicates how many units of resources to leak per second. The more time the part is declared broken, the bigger the leak.
## Methods


### CreateSmallLeak
This diagnostic method will create a small leak in the fuel tank.

### CreateMediumLeak
This diagnostic method will create a medium leak in the fuel tank.

### CreateLargeLeak
This diagnostic method will create a large leak in the fuel tank.

### CalculateLeakRate
Calculates a random fuel leak rate. The rate is a fixed amount depending upon whether the leak is a small, medium, or large hole.
> #### Return value
> A double containing the number of units per second that will be drained away from all resources in the tank.

### DumpResources
This method will completely drain away all resources in the tank. This can occur during a critical failure of the tank's quality check. It is made a public method for diagnostic purposes.

### LeakResources
This method will drain a bit of the tank's resources. It is typically called once per fixed update, but it's also provided as a public method for diagnostic purposes.

