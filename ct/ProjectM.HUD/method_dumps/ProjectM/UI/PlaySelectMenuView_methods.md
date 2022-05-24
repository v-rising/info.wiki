Type: PlaySelectMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void Awake()
		ProjectM.UI.SimpleStunButton joinGuideButton = this.JoinGuideButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = joinGuideButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'JoinGuideButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton joinAdvancedButton = this.JoinAdvancedButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = joinAdvancedButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'JoinAdvancedButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton soloCoopButton = this.SoloCoopButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = soloCoopButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'SoloCoopButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostServerButton = this.HostServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = hostServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'HostServerButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton backButton = this.BackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = backButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'GoBack' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void JoinGuideButton_OnClick()
		ulong local1 = 0

		ProjectM.UI.MainMenuNewView.InitialRefresh()
		System.Int32 20 = 20

		ProjectM.UI.ViewManager.GoToView(20) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void JoinAdvancedButton_OnClick()
		ulong local2 = 0

		ProjectM.UI.MainMenuNewView.InitialRefresh()
		ulong local3 = 0

		..ctor(local4) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayJoinMenuView/InitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void SoloCoopButton_OnClick()
		ProjectM.GameModeSelectionFlow _SelectedGameMode = this._SelectedGameMode
		ulong local3 = 0

		..ctor(local2) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayHostMenuView/InitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void HostServerButton_OnClick()
		ProjectM.GameModeSelectionFlow _SelectedGameMode = this._SelectedGameMode
		ulong local3 = 0

		..ctor(local4) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayHostMenuView/InitData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlaySelectMenuView>(this, local4) //(TContext inputContext, Int32 order)

		this.InitInitData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void InitInitData()
		ulong local2 = 0
		ulong local3 = 0
		this._SelectedGameMode = local2
		ulong local4 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PlaySelectMenuView/InitData>()
		local8[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.UI.PlaySelectMenuView/InitData> nativeArray2 = .ToComponentDataArray<ProjectM.UI.PlaySelectMenuView/InitData>()

		if (local3 < )
		    this._SelectedGameMode = 0

		    Unity.Entities.EntityManager entityManager2 = defaultWorld.EntityManager

		    .DestroyEntity()
		    local3 += 1
		endwhile
        
		goto INSN_18277DB96
        
		else
		local3 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local3 != 0)
        goto INSN_18277DC61
    endif

		if (local3 == 0)
        goto INSN_18277DBE7
    endif
		System.Int32 -1 = 4294967295

		if ( != 174)
        goto INSN_18277DBE7
    endif

		INSN_18277DBE7:
		throw new System.MissingMethodException()

		if (constant33 != 0)
        goto INSN_18277DC6C
    endif

		if (local3 == 0)
        goto INSN_18277DC27
    endif
		System.Int32 -1 = 4294967295

		if ( != 174)
        goto INSN_18277DC27
    endif

		INSN_18277DC27:

		.Dispose()

		if (constant40 != 0)
        goto INSN_18277DC77
    endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_18277DC61:

		INSN_18277DC6C:

		INSN_18277DC77:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void Update()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		System.String serverPath = general.ServerPath
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (clientSettings != 0)
		else

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(serverPath) //(String value)

		    if (isNullOrWhiteSpace != False)
		    else

		        System.String fullPath = System.IO.Path.GetFullPath(serverPath) //(String path)

		        System.Boolean boolean = System.IO.File.Exists(fullPath) //(String path)
		    endif
            
		    ProjectM.UI.SimpleStunButton soloCoopButton = this.SoloCoopButton

		    soloCoopButton.interactable = boolean
		    ProjectM.UI.SimpleStunButton hostServerButton = this.HostServerButton

		    hostServerButton.interactable = boolean
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 2 = 2

		    ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void GoBack()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectMenuView
	System.Void .ctor()

		base..ctor()
		return


