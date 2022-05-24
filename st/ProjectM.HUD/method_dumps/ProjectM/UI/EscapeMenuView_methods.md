Type: EscapeMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.EscapeMenuView>(this, local4) //(TContext inputContext, Int32 order)
		ProjectM.UI.MenuCollection menuCollection = this.MenuCollection

		menuCollection.SelectFirst()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnEnable()
		ulong local1 = 0
		this._ActiveConnectionData = local1
		this._ActiveConnectionData.ServerName = local1
		this._ActiveConnectionData.PrimaryConnectionString = local1
		this._ActiveConnectionData.SecondaryConnectionString = local1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		    if (existingSystem != 0)
		        ProjectM.ClientBootstrapSystem/ConnectionData activeConnectionData = existingSystem.ActiveConnectionData
		        this._ActiveConnectionData = activeConnectionData
		        System.String primaryConnectionString = existingSystem.ActiveConnectionData.PrimaryConnectionString
		        this._ActiveConnectionData.PrimaryConnectionString = primaryConnectionString
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void UpdateConnectionString()
		ulong local1 = 0
		this._ActiveConnectionData = local1
		this._ActiveConnectionData.ServerName = local1
		this._ActiveConnectionData.PrimaryConnectionString = local1
		this._ActiveConnectionData.SecondaryConnectionString = local1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		    if (existingSystem != 0)
		        ProjectM.ClientBootstrapSystem/ConnectionData activeConnectionData = existingSystem.ActiveConnectionData
		        this._ActiveConnectionData = activeConnectionData
		        System.String primaryConnectionString = existingSystem.ActiveConnectionData.PrimaryConnectionString
		        this._ActiveConnectionData.PrimaryConnectionString = primaryConnectionString
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void Update()
		ulong local2 = 0
		UnityEngine.RectTransform connectionInfoRect = this.ConnectionInfoRect

		[instruction error - managed method being called is null]

		if (this._ActiveConnectionData != 0)
		    ulong local5 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface = clientSettings.Interface
		    LocalizedText connectionInfoText1 = this.ConnectionInfoText1
		    StunLocalization.LocalizationKey connectionInfoKey = this.ConnectionInfoKey

		    if (interface.SteamerMode == False)
		        StunLocalization.LocalizedKeyValue[] local10 = new StunLocalization.LocalizedKeyValue[1]

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        local10[0] = constant20
		        local10[0] = local15
		        local10[0] = local16
		        local10[0] = local17

		        connectionInfoText1.Set(connectionInfoKey, local10) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		        System.String primaryConnectionString = this._ActiveConnectionData.PrimaryConnectionString

		        [instruction error - managed method being called is null]
		        LocalizedText connectionInfoText2 = this.ConnectionInfoText2

		        if (localizedKeyValue != 0)
		            ulong local22 = 0

		            StunShared.UI.UIHelper.SetActive<LocalizedText>(connectionInfoText2, local22) //(T behaviour, Boolean isActive)
		        else

		            StunShared.UI.UIHelper.SetActive<LocalizedText>(connectionInfoText2, True) //(T behaviour, Boolean isActive)
		            LocalizedText connectionInfoText22 = this.ConnectionInfoText2
		            System.String primaryConnectionString2 = this._ActiveConnectionData.PrimaryConnectionString

		            connectionInfoText22.ForceSet(primaryConnectionString2) //(String text)
		        endif
                
		        System.String secondaryConnectionString = this._ActiveConnectionData.SecondaryConnectionString

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(secondaryConnectionString) //(String value)
		        LocalizedText connectionInfoText3 = this.ConnectionInfoText3

		        if (isNullOrEmpty != False)
                    goto INSN_1812622E2
                endif

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(connectionInfoText3, True) //(T behaviour, Boolean isActive)
		        LocalizedText connectionInfoText32 = this.ConnectionInfoText3
		        System.String secondaryConnectionString2 = this._ActiveConnectionData.SecondaryConnectionString

		        connectionInfoText32.ForceSet(secondaryConnectionString2) //(String text)
		    else
		        StunLocalization.LocalizedKeyValue[] local33 = new StunLocalization.LocalizedKeyValue[1]

		        System.String string = .ToString()

		        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		        local33[0] = constant36
		        local33[0] = local39
		        local33[0] = local40
		        local33[0] = local41

		        connectionInfoText1.Set(connectionInfoKey, local33) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		        ulong local43 = 0
		        LocalizedText connectionInfoText23 = this.ConnectionInfoText2

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(connectionInfoText23, local43) //(T behaviour, Boolean isActive)
		        LocalizedText connectionInfoText33 = this.ConnectionInfoText3

		        INSN_1812622E2:
		        ulong local46 = 0

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(connectionInfoText33, local46) //(T behaviour, Boolean isActive)
		    endif
            

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		    if (world == 0)
                goto INSN_1812623D2
            endif

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		    local51[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1812623D2
            endif

		    ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		    LocalizedText castlePvPEnabledText = this.CastlePvPEnabledText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()
		    LocalizedText playerPvPEnabledText = this.PlayerPvPEnabledText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()

		    INSN_1812623D2:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnButtonClick_ResumeGame()
		ulong local2 = 0

		ProjectM.UI.ViewManager.GoToView(local2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnButtonClick_Options()
		System.Int32 15 = 15

		ProjectM.UI.ViewManager.GoToView(15) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnButtonClick_LeaveGame()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnButtonClick_ExitToDesktop()
		ulong local1 = 0

		UnityEngine.Application.Quit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void OnButtonClick_GoToUnstuckView()
		System.Int32 21 = 21

		ProjectM.UI.ViewManager.GoToView(21) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(0x40000000) //(InputFlag flag)

		if (isInputUpInThisContext != False)
		    ulong local5 = 0

		    ProjectM.UI.ViewManager.GoToView(local5) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void ResumeGame()
		ulong local2 = 0

		ProjectM.UI.ViewManager.GoToView(local2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EscapeMenuView
	System.Void .ctor()

		base..ctor()
		return


