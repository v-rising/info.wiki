Type: MainMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void Awake()
		UnityEngine.UI.Button hostButton = this.HostButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = hostButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'HostButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		UnityEngine.UI.Button connectButton = this.ConnectButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = connectButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'ConnectButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		UnityEngine.UI.Button exitButton = this.ExitButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick3 = exitButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'ExitButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		TMPro.TMP_InputField serverSaveName = this.ServerSaveName

		System.String string = UnityEngine.PlayerPrefs.GetString("LastServerSaveName", "Server01") //(String key, String defaultValue)

		serverSaveName.text = string
		ulong local20 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local23 = 0

		_InputSystem.AddInputContext<ProjectM.UI.MainMenuView>(this, local23) //(TContext inputContext, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void Update()
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		UnityEngine.UI.Button connectButton = this.ConnectButton
		System.String m_Text = connectIPInputField.m_Text

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		connectButton.interactable = boolean
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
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

		        this.LaunchGame()
		        return
		    endif
            

		    UnityEngine.Debug.LogError("We need a savename") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void ConnectButton_OnClick()
		TMPro.TMP_InputField connectIPInputField = this.ConnectIPInputField
		ulong local3 = 0

		Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		this.LaunchGame()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void LaunchGame(ProjectM.GameConnect launchData)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.GameConnect>()
		System.Int32 3 = 3

		ProjectM.UI.ViewManager.GoToView(3) //(ViewLocation view)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void ExitButton_OnClick()
		ulong local1 = 0

		UnityEngine.Application.Quit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuView
	System.Void .ctor()

		base..ctor()
		return


