Type: DisableConsoleKeybindingsOnFocus


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableConsoleKeybindingsOnFocus
	System.Void Awake()

		TMPro.TMP_InputField component = base.GetComponent<TMPro.TMP_InputField>()
		this._InputField = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableConsoleKeybindingsOnFocus
	System.Void Update()
		TMPro.TMP_InputField _InputField = this._InputField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InputField, local3) //(Object x, Object y)

		if (boolean != False)
		    TMPro.TMP_InputField _InputField2 = this._InputField

		    if (_InputField2.m_AllowInput != False)
		        Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		        UI._EnableKeybindingUpdates = False
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableConsoleKeybindingsOnFocus
	System.Void .ctor()

		base..ctor()
		return


