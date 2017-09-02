            
This class watches for the editor's launch button click events as well as vessel modification events. If the player loads a vessel from a High Bay or Hangar Bay, and then modifies the vessel in some way by adding or removing parts, then its vehicle integration efforts are declared failed. At this point BARIS resets the quality of each breakable part to pre-integration levels. To regain those levels, the player must re-load the vessel from the High Bay/Hangar Bay before attempting a launch.
        
## Fields

### Instance
An instance of the BARISLaunchButtonManager class.
### editorBayItem
The EditorBayItem object that was loaded from the High Bay or Hangar Bay

