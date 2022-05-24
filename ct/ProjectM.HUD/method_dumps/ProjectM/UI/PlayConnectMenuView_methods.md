Type: PlayConnectMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void Awake()
		ProjectM.UI.SimpleStunButton connectButton = this.ConnectButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = connectButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick_Connect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlayConnectMenuView>(this, local4) //(TContext inputContext, Int32 order)
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		System.String empty = System.String.Empty

		System.String string = UnityEngine.PlayerPrefs.GetString("ConnectIP", empty) //(String key, String defaultValue)

		connectIPInputField.SetTextWithoutNotify(string) //(String input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnButtonClick_Join()
		System.Int32 6 = 6

		ProjectM.UI.ViewManager.GoToView(6) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnButtonClick_Host()
		System.Int32 7 = 7

		ProjectM.UI.ViewManager.GoToView(7) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnButtonClick_Back()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnButtonClick_Connect()
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		System.String m_Text = connectIPInputField.m_Text

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)
		    TMPro.TMP_InputField connectIPInputField2 = this.ConnectIPInputField
		    System.String m_Text2 = connectIPInputField2.m_Text

		    UnityEngine.PlayerPrefs.SetString("ConnectIP", m_Text2) //(String key, String value)
		    ulong local10 = 0

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    ProjectM.UI.GameHelper.LaunchGame()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 2 = 2

		    ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayConnectMenuView
	System.Void .ctor()

		base..ctor()
		return


