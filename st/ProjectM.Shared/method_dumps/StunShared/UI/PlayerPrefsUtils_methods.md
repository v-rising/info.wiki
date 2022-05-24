Type: PlayerPrefsUtils


	Generated Pseudocode:

	Declaring Type: StunShared.UI.PlayerPrefsUtils
	static System.Boolean GetBool(System.String key, System.Boolean defaultValue)

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt(key, defaultValue) //(String key, Int32 defaultValue)
		System.Boolean local4 = int == 1
		return local4



	Generated Pseudocode:

	Declaring Type: StunShared.UI.PlayerPrefsUtils
	static System.Void SetBool(System.String key, System.Boolean val)

		UnityEngine.PlayerPrefs.SetInt(key, val) //(String key, Int32 value)
		return


