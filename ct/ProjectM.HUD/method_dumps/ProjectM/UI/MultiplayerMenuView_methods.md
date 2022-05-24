Type: MultiplayerMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.MultiplayerMenuView>(this, local4) //(TContext inputContext, Int32 order)
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		System.String empty = System.String.Empty

		System.String string = UnityEngine.PlayerPrefs.GetString("ConnectIP", empty) //(String key, String defaultValue)

		connectIPInputField.SetTextWithoutNotify(string) //(String input)
		TMPro.TMP_InputField serverSaveName = this.ServerSaveName

		System.String string2 = UnityEngine.PlayerPrefs.GetString("LastServerSaveName", "Server01") //(String key, String defaultValue)

		serverSaveName.text = string2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void HostButton_OnClick()
		TMPro.TMP_InputField serverSaveName = this.ServerSaveName
		System.String m_Text = serverSaveName.m_Text

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(m_Text) //(String value)

		if (isNullOrEmpty == False)
		    System.Int64 local5 = 32

		    System.String string = m_Text.Replace(local5, null) //(Char oldChar, Char newChar)
		    ulong local12 = 0
		    System.Int64 local14 = 0x2694

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		      = fixedString512.

		    if (m_Text == 0)

		        ProjectM.UI.GameHelper.LaunchGame()
		        return
		    endif
            

		    UnityEngine.Debug.LogError("We need a savename") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void ConnectButton_OnClick()
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		System.String m_Text = connectIPInputField.m_Text

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)
		    TMPro.TMP_InputField connectIPInputField2 = this.ConnectIPInputField
		    System.String m_Text2 = connectIPInputField2.m_Text

		    UnityEngine.PlayerPrefs.SetString("ConnectIP", m_Text2) //(String key, String value)
		    TMPro.TMP_InputField connectIPInputField3 = this.ConnectIPInputField
		    ulong local11 = 0

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    ProjectM.UI.GameHelper.LaunchGame()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void BackButton_OnClick()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 2 = 2

		    ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MultiplayerMenuView
	System.Void .ctor()

		base..ctor()
		return


