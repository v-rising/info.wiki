Type: MaterialChangeUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeUtility
	static System.Boolean get_MaterialChangeEnabled()
		  = .
		System.Int32 1 = 1

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt()
		System.Boolean local2 = int == 1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeUtility
	static System.Void set_MaterialChangeEnabled(System.Boolean value)
		  = .

		UnityEngine.PlayerPrefs.SetInt()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeUtility
	static System.Void .cctor()
		. = "materialchangeenabled"


