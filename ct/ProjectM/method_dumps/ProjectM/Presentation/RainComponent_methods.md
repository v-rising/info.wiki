Type: RainComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RainComponent
	System.Boolean get_ForceEnable()
		System.Boolean _ForceEnable = this._ForceEnable
		return _ForceEnable



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RainComponent
	System.Void set_ForceEnable(System.Boolean value)
		this._ForceEnable = value
		UnityEngine.GameObject rainGameObject = this.RainGameObject
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(rainGameObject, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Boolean _ForceEnable = this._ForceEnable
		    UnityEngine.GameObject rainGameObject2 = this.RainGameObject

		    StunShared.UI.UIHelper.SetActive(rainGameObject2, _ForceEnable) //(GameObject gameObject, Boolean isActive)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RainComponent
	System.Boolean GetForceRainEnabledState()
		ulong local2 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("forcerainenabled", local2) //(String key, Int32 defaultValue)
		System.Boolean local4 = int == 1
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RainComponent
	System.Void Start()
		ulong local2 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("forcerainenabled", local2) //(String key, Int32 defaultValue)
		UnityEngine.GameObject rainGameObject = this.RainGameObject
		System.Boolean local5 = int == 1
		this._ForceEnable = local5

		StunShared.UI.UIHelper.SetActive(rainGameObject, local5) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RainComponent
	System.Void .ctor()

		base..ctor()
		return


