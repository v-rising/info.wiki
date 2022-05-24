Type: AimPreviewUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewUtility
	static System.Boolean get_AimPreviewsEnabled()
		  = .
		System.Int32 1 = 1

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt()
		System.Boolean local2 = int == 1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewUtility
	static System.Void set_AimPreviewsEnabled(System.Boolean value)
		  = .

		UnityEngine.PlayerPrefs.SetInt()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AimPreviewUtility
	static System.Void .cctor()
		. = "aimpreviewsenabled"


