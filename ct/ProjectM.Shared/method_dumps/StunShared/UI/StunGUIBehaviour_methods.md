Type: StunGUIBehaviour


	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	System.Void Awake()

		UnityEngine.GameObject gameObject = base.gameObject
		this.<CachedGameObject>k__BackingField = gameObject



	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()

		UnityEngine.GameObject gameObject = base.gameObject
		this.<CachedGameObject>k__BackingField = gameObject



	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	UnityEngine.GameObject get_CachedGameObject()
		UnityEngine.GameObject CachedGameObject = this.<CachedGameObject>k__BackingField
		return CachedGameObject



	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	System.Void set_CachedGameObject(UnityEngine.GameObject value)
		this.<CachedGameObject>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	UnityEngine.RectTransform get_Rect()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.RectTransform component = base.GetComponent<UnityEngine.RectTransform>()
		    this._Rect = component
		    return component
		endif
        
		return boolean



	Generated Pseudocode:

	Declaring Type: StunShared.UI.StunGUIBehaviour
	System.Void .ctor()

		base..ctor()
		return


