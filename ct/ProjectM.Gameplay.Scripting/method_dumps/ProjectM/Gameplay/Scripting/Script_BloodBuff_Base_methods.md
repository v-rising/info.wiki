Type: Script_BloodBuff_Base


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Base
	static System.Single GetLerpedValue(System.Single bloodQuality, System.Single requiredBloodQuality, System.Single minValue, System.Single maxValue)

		if (requiredBloodQuality < 100)
		    return bloodQuality
		endif
        
		bloodQuality = maxValue
		return bloodQuality



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Base
	System.Void .ctor()

		base..ctor()
		return


