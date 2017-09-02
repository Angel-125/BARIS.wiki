While BARIS automatically adds the appropriate breakable part modules and quality control module, it will only do so if it doesn't detect the modules in your config files. When BARIS adds the modules, it uses default values, but you can add them to your own parts if desired. If you do, make sure that the breakable module appears **after** the part module it is intended to control, but **before** ModuleQualityControl. As an example, refer to the following:



	MODULE
	{
		name = ModuleEnginesFX
                //ModuleEnginesFX parameters here
	}

	MODULE
	{
		name = ModuleBreakableEngine
		qualityCheckSkill = FullVesselControlSkill
	}

	MODULE
	{
		name = ModuleQualityControl
		mtbf = 12
		qualityCheckSkill = FullVesselControlSkill
	}
`