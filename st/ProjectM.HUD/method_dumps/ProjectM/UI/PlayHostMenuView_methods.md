Type: PlayHostMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.String get_UserPresetsPath()
		ulong local1 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ServerSettingsPresets") //(String path1, String path2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Awake()
		ulong local1 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ServerSettingsPresets") //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string) //(String path)

		if (boolean == False)

		    System.String userPresetsPath = this.UserPresetsPath

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(userPresetsPath) //(String path)
		endif
        
		ProjectM.UI.SimpleStunButton hostNewButton = this.HostNewButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = hostNewButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick_HostNewServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostSavedButton = this.HostSavedButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = hostSavedButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'OnButtonClick_HostSavedServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton openAdvancedOptionsButton = this.OpenAdvancedOptionsButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = openAdvancedOptionsButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'OnButtonClick_OpenAdvancedOptions' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton closeAdvancedOptionsButton = this.CloseAdvancedOptionsButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = closeAdvancedOptionsButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'OnButtonClick_CloseAdvancedOptions' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton backToMainMenuButton = this.BackToMainMenuButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = backToMainMenuButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'OnButtonClick_BackToMainMenu' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton startNewServerButton = this.StartNewServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = startNewServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'OnButtonClick_StartNewServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectHostInGameServerButton = this.SelectHostInGameServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = selectHostInGameServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'<Awake>b__102_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectHostDedicatedServerButton = this.SelectHostDedicatedServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick8 = selectHostDedicatedServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'<Awake>b__102_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick8.AddListener(unityAction8) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectRentServerButton = this.SelectRentServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick9 = selectRentServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		unityAction9..ctor(this, {'<Awake>b__102_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick9.AddListener(unityAction9) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostSelectBackButton = this.HostSelectBackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick10 = hostSelectBackButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction10 = new UnityEngine.Events.UnityAction()

		unityAction10..ctor(this, {'HostSelectBackButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick10.AddListener(unityAction10) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvE = this.GameModeSelectButton_PvE
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick11 = gameModeSelectButton_PvE.m_OnClick
		UnityEngine.Events.UnityAction unityAction11 = new UnityEngine.Events.UnityAction()

		unityAction11..ctor(this, {'<Awake>b__102_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick11.AddListener(unityAction11) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvP = this.GameModeSelectButton_PvP
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick12 = gameModeSelectButton_PvP.m_OnClick
		UnityEngine.Events.UnityAction unityAction12 = new UnityEngine.Events.UnityAction()

		unityAction12..ctor(this, {'<Awake>b__102_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick12.AddListener(unityAction12) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostNewBackButton = this.HostNewBackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick13 = hostNewBackButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction13 = new UnityEngine.Events.UnityAction()

		unityAction13..ctor(this, {'HostNewBackButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick13.AddListener(unityAction13) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostNewOpenLoadPresetPopupButton = this.HostNewOpenLoadPresetPopupButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick14 = hostNewOpenLoadPresetPopupButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction14 = new UnityEngine.Events.UnityAction()

		unityAction14..ctor(this, {'OnButtonClick_OpenLoadPresetPopup' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick14.AddListener(unityAction14) //(UnityAction call)
		ProjectM.UI.SimpleStunButton backToHostNewButton = this.BackToHostNewButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick15 = backToHostNewButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction15 = new UnityEngine.Events.UnityAction()

		unityAction15..ctor(this, {'AdvancedSettingsBackButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick15.AddListener(unityAction15) //(UnityAction call)
		ProjectM.UI.SimpleStunButton openSavePresetPopupButton = this.OpenSavePresetPopupButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick16 = openSavePresetPopupButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction16 = new UnityEngine.Events.UnityAction()

		unityAction16..ctor(this, {'OnButtonClick_OpenSavePresetPopup' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick16.AddListener(unityAction16) //(UnityAction call)
		ProjectM.UI.SimpleStunButton openLoadPresetPopupButton = this.OpenLoadPresetPopupButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick17 = openLoadPresetPopupButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction17 = new UnityEngine.Events.UnityAction()

		unityAction17..ctor(this, {'OnButtonClick_OpenLoadPresetPopup' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick17.AddListener(unityAction17) //(UnityAction call)
		ProjectM.UI.SimpleStunButton saveSettingsButton = this.SaveSettingsButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick18 = saveSettingsButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction18 = new UnityEngine.Events.UnityAction()

		unityAction18..ctor(this, {'OnButtonClick_SaveSettings' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick18.AddListener(unityAction18) //(UnityAction call)
		ProjectM.UI.SimpleStunButton cancelLoadPresetButton = this.CancelLoadPresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick19 = cancelLoadPresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction19 = new UnityEngine.Events.UnityAction()

		unityAction19..ctor(this, {'OnButtonClick_CancelLoadPreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick19.AddListener(unityAction19) //(UnityAction call)
		ProjectM.UI.SimpleStunButton loadPresetButton = this.LoadPresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick20 = loadPresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction20 = new UnityEngine.Events.UnityAction()

		unityAction20..ctor(this, {'OnButtonClick_LoadPreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick20.AddListener(unityAction20) //(UnityAction call)
		ProjectM.UI.SimpleStunButton cancelDeletePresetButton = this.CancelDeletePresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick21 = cancelDeletePresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction21 = new UnityEngine.Events.UnityAction()

		unityAction21..ctor(this, {'OnButtonClick_CancelDeletePreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick21.AddListener(unityAction21) //(UnityAction call)
		ProjectM.UI.SimpleStunButton deletePresetButton = this.DeletePresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick22 = deletePresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction22 = new UnityEngine.Events.UnityAction()

		unityAction22..ctor(this, {'OnButtonClick_DeletePreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick22.AddListener(unityAction22) //(UnityAction call)
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = presetNameInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction23 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction23..ctor(this, {'OnValueChange_PresetNameInputField' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction23) //(UnityAction`1 call)
		ProjectM.UI.SimpleStunButton cancelSavePresetButton = this.CancelSavePresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick23 = cancelSavePresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction24 = new UnityEngine.Events.UnityAction()

		unityAction24..ctor(this, {'OnButtonClick_CancelSavePreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick23.AddListener(unityAction24) //(UnityAction call)
		ProjectM.UI.SimpleStunButton savePresetButton = this.SavePresetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick24 = savePresetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction25 = new UnityEngine.Events.UnityAction()

		unityAction25..ctor(this, {'OnButtonClick_SavePreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick24.AddListener(unityAction25) //(UnityAction call)
		ProjectM.UI.SimpleStunButton unsavedChanges_NoButton = this.UnsavedChanges_NoButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick25 = unsavedChanges_NoButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction26 = new UnityEngine.Events.UnityAction()

		unityAction26..ctor(this, {'OnButtonClick_UnsavedChanges_No' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick25.AddListener(unityAction26) //(UnityAction call)
		ProjectM.UI.SimpleStunButton unsavedChanges_YesButton = this.UnsavedChanges_YesButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick26 = unsavedChanges_YesButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction27 = new UnityEngine.Events.UnityAction()

		unityAction27..ctor(this, {'OnButtonClick_UnsavedChanges_Yes' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick26.AddListener(unityAction27) //(UnityAction call)
		TMPro.TMP_InputField serverNameInputField = this.ServerNameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = serverNameInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction28 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction28..ctor(this, {'ServerNameInputField_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction28) //(UnityAction`1 call)
		TMPro.TMP_InputField passwordInputField = this.PasswordInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged3 = passwordInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction29 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction29..ctor(this, {'PasswordInputField_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged3.AddListener(unityAction29) //(UnityAction`1 call)
		TMPro.TMP_InputField serverDescriptionInputField = this.ServerDescriptionInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged4 = serverDescriptionInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction30 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction30..ctor(this, {'ServerDescriptionInputField_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged4.AddListener(unityAction30) //(UnityAction`1 call)
		TMPro.TMP_InputField maxUsersInputField = this.MaxUsersInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged5 = maxUsersInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction31 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction31..ctor(this, {'MaxUsersInputField_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged5.AddListener(unityAction31) //(UnityAction`1 call)
		TMPro.TMP_InputField serverNameInputField2 = this.ServerNameInputField
		System.Int32 64 = 64

		serverNameInputField2.characterLimit = 64
		TMPro.TMP_InputField passwordInputField2 = this.PasswordInputField
		System.Int32 64 = 64

		passwordInputField2.characterLimit = 64
		StunShared.UI.UI_Cache`1<ProjectM.UI.SaveListEntryComponent> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.SaveListEntryComponent>()

		uI_Cache..ctor()
		this._SaveEntries = uI_Cache
		StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		uI_Cache2..ctor()
		this._PresetEntriesCache = uI_Cache2
		UnityEngine.RectTransform advancedSettingsPopupNode = this.AdvancedSettingsPopupNode

		UnityEngine.GameObject gameObject = advancedSettingsPopupNode.gameObject
		ulong local174 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local174) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OpenURL(System.String url)

		[instruction error - managed method being called is null]

		if ("https://" == 0)

		    System.String string = url.ToLower()

		    System.Boolean boolean = string.StartsWith("https://") //(String value)

		    if (boolean != False)

		        UnityEngine.Application.OpenURL(url) //(String url)
		    endif
            

		    UnityEngine.Debug.LogException()
		    return
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlayHostMenuView>(this, local4) //(TContext inputContext, Int32 order)

		this.InitInitData()

		System.Boolean boolean = this.TryCloseActivePopup()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void InitInitData()
		ulong local2 = 0
		ulong local3 = 0
		this._HostMode = 1
		ulong local4 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PlayHostMenuView/InitData>()
		local8[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.UI.PlayHostMenuView/InitData> nativeArray2 = .ToComponentDataArray<ProjectM.UI.PlayHostMenuView/InitData>()

		if (local3 < )
		    this._HostMode = local3
		    this._SelectedGameMode = local3

		    Unity.Entities.EntityManager entityManager2 = defaultWorld.EntityManager

		    .DestroyEntity()
		    local3 += 1
		endwhile
        
		goto INSN_180839770
        
		else
		local3 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local3 != 0)
        goto INSN_180839879
    endif

		if (local3 == 0)
        goto INSN_1808397C1
    endif
		System.Int32 -1 = 4294967295

		if ( != 194)
        goto INSN_1808397C1
    endif

		INSN_1808397C1:
		throw new System.MissingMethodException()

		if (constant35 != 0)
        goto INSN_180839884
    endif

		if (local3 == 0)
        goto INSN_18083980D
    endif
		System.Int32 -1 = 4294967295

		if ( != 194)
        goto INSN_18083980D
    endif

		INSN_18083980D:
		ulong local24 = 0

		.Dispose()

		if (constant43 != 0)
        goto INSN_18083988F
    endif

		if (-1 != 0)
        goto INSN_180839857
    endif

		.SwitchView(local24) //(ViewState state)
		return

		INSN_180839857:

		if (-1 != 1)
        goto INSN_180839848
    endif
		throw new System.NullReferenceException()

		INSN_180839879:

		INSN_180839884:

		INSN_18083988F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Init_HostSelectHosting()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Init_HostSavedServer()
		ulong local1 = 0

		System.Collections.Generic.List`1<ProjectM.SaveFileData> serversWithSaves = ProjectM.ServerRuntimeSettings.GetServersWithSaves()
		this._ServerSaves = serversWithSaves
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _ServerSaves = this._ServerSaves
		System.Comparison`1<ProjectM.SaveFileData> <>9__108_0 = ProjectM.UI.PlayHostMenuView/<>c.<>9__108_0

		if (<>9__108_0 == 0)
		    ProjectM.UI.PlayHostMenuView/<>c <>c = ProjectM.UI.PlayHostMenuView/<>c.<>9
		    System.Comparison`1<ProjectM.SaveFileData> comparison = new System.Comparison`1<ProjectM.SaveFileData>()

		    comparison..ctor(<>c, {'<Init_HostSavedServer>b__108_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.PlayHostMenuView/<>c.<>9 = comparison
		endif
        

		_ServerSaves.Sort(<>9__108_0) //(Comparison`1 comparison)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Init_HostNewServer()
		ProjectM.UI.PlayHostMenuView/ViewState _CurrentViewState = this._CurrentViewState
		ulong local2 = 0

		if (_CurrentViewState == -3)
		    System.Int32 1 = 1
		else
		    System.Boolean local3 = _CurrentViewState == 1

		    if (_CurrentViewState != 1)

		        if (this._ServerGameSettings == local2)
		        endif
                
		        ProjectM.GameModeSelectionFlow _SelectedGameMode = this._SelectedGameMode

		        this.InitGameSettings(_SelectedGameMode) //(GameModeSelectionFlow gameMode)

		        Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		        if (world != 0)

		            ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		            if (existingSystem != 0)

		                System.Boolean boolean = existingSystem.TryGetPersonaName()

		                if (boolean != False)

		                    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace()

		                    if (isNullOrWhiteSpace == False)
		                        System.Int32 3 = 3

		                        System.Boolean boolean2 = existingSystem.EndsWith("s", 3) //(String value, StringComparison comparisonType)

		                        if (boolean2 != False)
		                        endif
                                

		                        System.String string = System.String.Concat()
		                    endif
                            
		                    TMPro.TMP_InputField serverNameInputField = this.ServerNameInputField

		                    System.String string2 = System.String.Concat("", "World") //(String str0, String str1)

		                    serverNameInputField.SetTextWithoutNotify(string2) //(String input)

		                    if (local3 != False)
                                goto INSN_18083F035
                            endif
		                endif
                        

		                if (this._ServerHostSettings != local2)
                            goto INSN_18083F060
                        endif

		                INSN_18083F035:
		                ProjectM.ServerHostSettings serverHostSettings = new ProjectM.ServerHostSettings()

		                serverHostSettings..ctor()
		                this._ServerHostSettings = serverHostSettings

		                INSN_18083F060:

		                this.CheckGameSettingsPresetMatch()
		                System.Int32 40 = 40

		                System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ServerHostMaxUsers", 40) //(String key, Int32 defaultValue)

		                System.String string3 = .ToString()
		                TMPro.TMP_InputField maxUsersInputField = this.MaxUsersInputField

		                maxUsersInputField.SetTextWithoutNotify(string3) //(String input)
		                ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		                ProjectM.GameModeType gameModeType = _ServerGameSettings.GameModeType
		                ulong local33 = 0

		                this.SetGameMode(gameModeType, local33) //(GameModeType gameMode, Boolean initializeSettings)
		                System.Int32 40 = 40

		                System.Int32 int2 = UnityEngine.PlayerPrefs.GetInt("ServerHostMaxUsers", 40) //(String key, Int32 defaultValue)
		                StunLocalization.LocalizationKey lK_MaxPlayers_Tooltip = this.LK_MaxPlayers_Tooltip
		                ProjectM.UI.CustomGameSettings_Slider maxUsersSlider = this.MaxUsersSlider

		                ..ctor()
		                System.Action`1<System.Single> action = new System.Action`1<System.Single>()

		                action..ctor(this, {'<Init_HostNewServer>b__109_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                maxUsersSlider.Initialize()
		                ProjectM.UI.CustomGameSettings_Checkbox onlyLocalPlayCheckbox = this.OnlyLocalPlayCheckbox
		                LocalizedText headerText = onlyLocalPlayCheckbox.HeaderText
		                System.Action`1<System.Boolean> action2 = new System.Action`1<System.Boolean>()

		                action2..ctor(this, {'<Init_HostNewServer>b__109_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                System.Boolean local48 = int2 == 1

		                onlyLocalPlayCheckbox.Initialize()
		                StunLocalization.LocalizationKey lK_ClanSize_Tooltip = this.LK_ClanSize_Tooltip
		                ProjectM.UI.CustomGameSettings_Slider clanSizeSlider = this.ClanSizeSlider

		                onlyLocalPlayCheckbox..ctor(this) //(T value)
		                ProjectM.ServerGameSettings _ServerGameSettings2 = this._ServerGameSettings
		                System.Action`1<System.Single> action3 = new System.Action`1<System.Single>()

		                action3..ctor(this, {'<Init_HostNewServer>b__109_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                clanSizeSlider.Initialize()

		                this.CheckStartNewButton()
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void SetGameMode(ProjectM.GameModeType gameMode, System.Boolean initializeSettings)

		if (constant1 == 0)
		endif
        
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		_ServerGameSettings.GameModeType = gameMode

		if (initializeSettings == False)
            goto INSN_1808411A1
        endif

		if (gameMode != constant6)
            goto INSN_18084118C
        endif

		INSN_18084118C:

		if (gameMode != constant7)
            goto INSN_1808411A1
        endif

		this.InitGameSettings()

		INSN_1808411A1:
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider = this.ClanSizeSlider
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clanSizeSlider, local8) //(Object x, Object y)

		if (initializeSettings == boolean)
            goto INSN_1808411FD
        endif
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider2 = this.ClanSizeSlider
		ProjectM.ServerGameSettings _ServerGameSettings2 = this._ServerGameSettings
		_ServerGameSettings2.ClanSize = clanSizeSlider2

		INSN_1808411FD:
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvE = this.GameModeSelectButton_PvE
		System.Boolean local13 = gameMode == constant17

		gameModeSelectButton_PvE.ForceHilight = local13
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvP = this.GameModeSelectButton_PvP
		System.Boolean local16 = gameMode == constant19

		gameModeSelectButton_PvP.ForceHilight = local16

		if (initializeSettings == False)
            goto INSN_180841241
        endif

		this.CheckGameSettingsPresetMatch()

		INSN_180841241:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnGameModeChanged(System.Int32 oldIndex, System.Int32 newIndex)
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		_ServerGameSettings.GameModeType = newIndex

		if (newIndex != 0)

		    if (newIndex == 1)
		        oldIndex = newIndex
		    else
		        ulong local4 = 0
		    endif
            

		    this.InitGameSettings(local4) //(GameModeSelectionFlow gameMode)
		endif
        

		this.CheckGameSettingsPresetMatch()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void InitGameSettings(ProjectM.GameModeSelectionFlow gameMode)
		ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		serverGameSettings..ctor()
		this._ServerGameSettings = serverGameSettings

		if (gameMode != constant10)

		    if (gameMode != constant10)

		        if (gameMode != constant11)
		            ProjectM.UI.PlayHostMenuView/HostMode _HostMode = this._HostMode

		            if (_HostMode == 0)
		                _HostMode. = 0
		                return
		            endif
                    

		            if (_HostMode == 1)
		                _HostMode. = 1
		            endif
                    
		        else
		        else
		            ulong local7 = 0
		        endif
                
		        GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		        System.Collections.Generic.List`1<GameBalanceSettingsMapping/SettingPreset> settingPresets = settingsLocalizationMapping.SettingPresets
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Int32 0 = 0
		        T[] _items = settingPresets._items
		        T t = _items[]

		        System.Boolean boolean = UnityEngine.Object.op_Inequality()

		        if (boolean != False)

		            [instruction error - managed method being called is null]

		            ProjectM.ServerGameSettings serverGameSettings2 = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.ServerGameSettings>()
		            this._ServerGameSettings = serverGameSettings2
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryGetPresetFileNameByHostMode(ProjectM.UI.PlayHostMenuView/HostMode hostMode, System.String& fileName)
		ProjectM.UI.PlayHostMenuView/HostMode _HostMode = this._HostMode

		if (_HostMode == 0)
		    fileName. = "StandardPvE.json"
		    return True
		endif
        

		if (_HostMode != 1)
            goto INSN_180841F40
        endif
		fileName. = "StandardPvP.json"
		return True

		INSN_180841F40:
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryGetPresetFileNameByGameMode(ProjectM.GameModeType gameMode, System.String& fileName)

		if (gameMode == constant5)
		    fileName. = "StandardPvE.json"
		    return True
		endif
        

		if (gameMode != constant10)
            goto INSN_180841E8E
        endif
		fileName. = "StandardPvP.json"
		return gameMode

		INSN_180841E8E:
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryGetPresetIndexByGameMode(ProjectM.GameModeSelectionFlow gameMode, System.Int32& index)

		if (gameMode != constant1)

		    if (gameMode != constant1)

		        if (gameMode != constant2)
		            ulong local3 = 0
		            return local3
		        endif
                
		        System.Int64 local4 = 1
		        return local4
		    endif
            
		    System.Int64 local5 = 1
		    return local5
		endif
        
		System.Int64 local6 = 1
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CheckGameSettingsPresetMatch()
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings

		System.String string = _ServerGameSettings.ToTemplateHash()

		System.Boolean boolean = this.TryFindMatchingPreset()

		if (boolean == False)

		    System.Boolean boolean2 = this.TryFindMatchingPreset()
		    LocalizedText matchingGameModeText = this.MatchingGameModeText

		    if (boolean2 == False)
		        StunLocalization.LocalizationKey lK_Custom = this.LK_Custom

		        matchingGameModeText.Set(lK_Custom) //(LocalizationKey localizationKey)
		        return
		    endif
            
		      = local1.

		    System.String localizedStringOrDefault = StunShared.UI.UIHelper.GetLocalizedStringOrDefault()

		    matchingGameModeText.ForceSet(localizedStringOrDefault) //(String text)
		    return
		endif
        
		LocalizedText matchingGameModeText2 = this.MatchingGameModeText
		  = local1.

		System.String localizedStringOrDefault2 = StunShared.UI.UIHelper.GetLocalizedStringOrDefault()

		matchingGameModeText2.ForceSet(localizedStringOrDefault2) //(String text)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryFindMatchingPreset(System.String presetHash, ProjectM.UI.ServerSettingsPresetType presetType, ProjectM.ServerGameSettingsTemplate& template)
		System.Int32 local4 = presetType.value__

		if (local4 == 0)
		    GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		    ulong local7 = 0
		    ulong local8 = 0
		    ulong local9 = 0
		    System.Collections.Generic.List`1<GameBalanceSettingsMapping/SettingPreset> settingPresets = settingsLocalizationMapping.SettingPresets

		    if (local8 >= )
                goto INSN_180841DA5
            endif
		    System.Collections.Generic.List`1<GameBalanceSettingsMapping/SettingPreset> settingPresets2 = settingsLocalizationMapping.SettingPresets
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = settingPresets2._items
		    T t = _items[local9]
		    T t2 = _items[local9]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)

		        [instruction error - managed method being called is null]

		        ProjectM.ServerGameSettings serverGameSettings = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.ServerGameSettings>()

		        System.String string = serverGameSettings.ToTemplateHash()

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(string) //(String value)

		        if (isNullOrWhiteSpace == False)
		            System.Int32 2 = 2

		            System.Boolean boolean2 = string.Equals(presetHash, 2) //(String value, StringComparison comparisonType)

		            if (boolean2 != False)
                        goto INSN_180841BFD
                    endif
		        endif
                
		        GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping
		        local7 += 1
		        local9 += 40

		        INSN_180841BFD:
		        ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate = new ProjectM.ServerGameSettingsTemplate()

		        serverGameSettingsTemplate..ctor()

		        System.String string2 = StunLocalization.Localization.Get()
		        serverGameSettingsTemplate.Name = string2

		        System.String string3 = StunLocalization.Localization.Get()
		        serverGameSettingsTemplate.Description = string3
		        serverGameSettingsTemplate.Settings = 
		        template. = serverGameSettingsTemplate
		    else

		        if (local4 == 1)

		            System.String userPresetsPath = this.UserPresetsPath

		            System.String[] files = System.IO.Directory.GetFiles(userPresetsPath, "*.json") //(String path, String searchPattern)

		            if (files == 0)
                        goto INSN_180841DA5
                    endif

		            if (files.Length == 0)
                        goto INSN_180841DA5
                    endif
		            ulong local43 = 0
		            ulong local44 = 0
		            System.Int32 length = files.Length

		            if (local44 >= length)
                        goto INSN_180841DA5
                    endif
		            System.String string4 = files[local43]
		            ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate2 = new ProjectM.ServerGameSettingsTemplate()

		            serverGameSettingsTemplate2..ctor(string4) //(String path)
		            ProjectM.ServerGameSettings settings = serverGameSettingsTemplate2.Settings

		            System.String string5 = settings.FullJsonHash()

		            System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(string5) //(String value)

		            if (isNullOrWhiteSpace2 == False)
		                System.Int32 2 = 2

		                System.Boolean boolean3 = string5.Equals(presetHash, 2) //(String value, StringComparison comparisonType)

		                if (boolean3 != False)
                            goto INSN_180841D67
                        endif
		            endif
                    
		            local43 += 1

		            INSN_180841D67:
		            template. = serverGameSettingsTemplate2
		        else

		            UnityEngine.Debug.LogWarning("TryFindMatchingPreset - Unknown ServerSettingsPresetType!") //(Object message)

		            INSN_180841DA5:
		            ulong local59 = 0
		        endif
                
		        return local59
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Init_CustomSettings()
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		this.ClearCustomSettings()
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings

		System.Object object = _ServerGameSettings.Clone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local9 = 0
		endif
        
		this._ServerGameSettings_Edit = object
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit
		enumeratorInstance.sgs = _ServerGameSettings_Edit
		ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		serverGameSettings..ctor()
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		StunLocalization.LocalizationKey gameSettingsKey = settingsLocalizationMapping.GameSettingsKey
		UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		ProjectM.UI.CustomGameSettings_Label label1Prefab = this.Label1Prefab

		ProjectM.UI.CustomGameSettings_Label customGameSettings_Label = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Label>(label1Prefab, customSettingsNode) //(T prefab, RectTransform anchor)

		customGameSettings_Label.Initialize(gameSettingsKey) //(LocalizationKey textKey)
		ProjectM.ServerGameSettings serverGameSettings2 = enumeratorInstance.sgs
		System.Boolean allowGlobalChat = serverGameSettings.AllowGlobalChat
		System.Boolean allowGlobalChat2 = serverGameSettings2.AllowGlobalChat
		System.Action`1<System.Boolean> action = new System.Action`1<System.Boolean>()

		action..ctor(enumeratorInstance, {'<Init_CustomSettings>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.CustomGameSettings_Checkbox customGameSettings_Checkbox = this.AddCheckbox("AllowGlobalChat", allowGlobalChat, allowGlobalChat2, action) //(String identifier, Boolean defValue, Boolean initValue, Action`1 onValueChange)
		ProjectM.PlayerInteractionSettings playerInteractionSettings = serverGameSettings.PlayerInteractionSettings
		ProjectM.ServerGameSettings serverGameSettings3 = enumeratorInstance.sgs
		ProjectM.PlayerInteractionSettings playerInteractionSettings2 = serverGameSettings3.PlayerInteractionSettings
		GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping
		System.Collections.Generic.List`1<GameBalanceSettingsMapping/TimeZoneNameMapping> timeZoneNames = settingsLocalizationMapping2.TimeZoneNames
		System.Func`2<GameBalanceSettingsMapping/TimeZoneNameMapping,StunLocalization.LocalizationKey> <>9__118_1 = ProjectM.UI.PlayHostMenuView/<>c.<>9__118_1

		if (<>9__118_1 != 0)
            goto INSN_18083A7DC
        endif
		ProjectM.UI.PlayHostMenuView/<>c <>c = ProjectM.UI.PlayHostMenuView/<>c.<>9
		System.Func`2<GameBalanceSettingsMapping/TimeZoneNameMapping,StunLocalization.LocalizationKey> func = new System.Func`2<GameBalanceSettingsMapping/TimeZoneNameMapping,StunLocalization.LocalizationKey>()

		func..ctor(<>c, {'<Init_CustomSettings>b__118_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.PlayHostMenuView/<>c.<>9 = func

		INSN_18083A7DC:

		System.Collections.Generic.IEnumerable`1<GameBalanceSettingsMapping/TimeZoneNameMapping> iEnumerable = System.Linq.Enumerable.Select<GameBalanceSettingsMapping/TimeZoneNameMapping, StunLocalization.LocalizationKey>(timeZoneNames, func) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> list = System.Linq.Enumerable.ToList<StunLocalization.LocalizationKey>(iEnumerable) //(IEnumerable`1 source)
		System.Action`2<System.Int32,System.Int32> action2 = new System.Action`2<System.Int32,System.Int32>()

		action2..ctor(enumeratorInstance, {'<Init_CustomSettings>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.CustomGameSettings_Selector customGameSettings_Selector = this.AddSelector()
		GameBalanceSettingsMapping settingsLocalizationMapping3 = this.SettingsLocalizationMapping
		StunLocalization.LocalizationKey playerInteractionSettingsKey = settingsLocalizationMapping3.PlayerInteractionSettingsKey
		UnityEngine.RectTransform customSettingsNode2 = this.CustomSettingsNode
		ProjectM.UI.CustomGameSettings_Label label1Prefab2 = this.Label1Prefab

		ProjectM.UI.CustomGameSettings_Label customGameSettings_Label2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Label>(label1Prefab2, customSettingsNode2) //(T prefab, RectTransform anchor)

		customGameSettings_Label2.Initialize(playerInteractionSettingsKey) //(LocalizationKey textKey)
		ProjectM.ServerGameSettings serverGameSettings4 = enumeratorInstance.sgs
		GameBalanceSettingsMapping settingsLocalizationMapping4 = this.SettingsLocalizationMapping
		System.Collections.Generic.List`1<GameBalanceSettingsMapping/DeathContainerNameMapping> deathContainerNames = settingsLocalizationMapping4.DeathContainerNames
		System.Func`2<GameBalanceSettingsMapping/DeathContainerNameMapping,StunLocalization.LocalizationKey> <>9__118_3 = ProjectM.UI.PlayHostMenuView/<>c.<>9__118_3

		if (<>9__118_3 != 0)
            goto INSN_18083A9E3
        endif
		ProjectM.UI.PlayHostMenuView/<>c <>c2 = ProjectM.UI.PlayHostMenuView/<>c.<>9
		System.Func`2<GameBalanceSettingsMapping/DeathContainerNameMapping,StunLocalization.LocalizationKey> func2 = new System.Func`2<GameBalanceSettingsMapping/DeathContainerNameMapping,StunLocalization.LocalizationKey>()

		func2..ctor(<>c2, {'<Init_CustomSettings>b__118_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UI.PlayHostMenuView/<>c.<>9 = func2

		INSN_18083A9E3:

		System.Collections.Generic.IEnumerable`1<GameBalanceSettingsMapping/DeathContainerNameMapping> iEnumerable2 = System.Linq.Enumerable.Select<GameBalanceSettingsMapping/DeathContainerNameMapping, StunLocalization.LocalizationKey>(deathContainerNames, func2) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> list2 = System.Linq.Enumerable.ToList<StunLocalization.LocalizationKey>(iEnumerable2) //(IEnumerable`1 source)
		System.Action`2<System.Int32,System.Int32> action3 = new System.Action`2<System.Int32,System.Int32>()

		action3..ctor(enumeratorInstance, {'<Init_CustomSettings>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.CustomGameSettings_Selector customGameSettings_Selector2 = this.AddSelector()
		ProjectM.ServerGameSettings serverGameSettings5 = enumeratorInstance.sgs

		if (serverGameSettings5.GameModeType != constant326)
            goto INSN_18083B79F
        endif
		GameBalanceSettingsMapping settingsLocalizationMapping5 = this.SettingsLocalizationMapping
		System.Collections.Generic.List`1<GameBalanceSettingsMapping/PvPProtectionModeMapping> pvPProtectionNames = settingsLocalizationMapping5.PvPProtectionNames
		System.Func`2<GameBalanceSettingsMapping/PvPProtectionModeMapping,StunLocalization.LocalizationKey> <>9__118_5 = ProjectM.UI.PlayHostMenuView/<>c.<>9__118_5

		if (<>9__118_5 != 0)
            goto INSN_18083AB67
        endif
		ProjectM.UI.PlayHostMenuView/<>c <>c3 = ProjectM.UI.PlayHostMenuView/<>c.<>9
		System.Func`2<GameBalanceSettingsMapping/PvPProtectionModeMapping,StunLocalization.LocalizationKey> func3 = new System.Func`2<GameBalanceSettingsMapping/PvPProtectionModeMapping,StunLocalization.LocalizationKey>()

		func3..ctor(<>c3, {'<Init_CustomSettings>b__118_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		ProjectM.UI.PlayHostMenuView/<>c.<>9 = func3

		INSN_18083AB67:

		System.Collections.Generic.IEnumerable`1<GameBalanceSettingsMapping/PvPProtectionModeMapping> iEnumerable3 = System.Linq.Enumerable.Select<GameBalanceSettingsMapping/PvPProtectionModeMapping, StunLocalization.LocalizationKey>(pvPProtectionNames, func3) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> list3 = System.Linq.Enumerable.ToList<StunLocalization.LocalizationKey>(iEnumerable3) //(IEnumerable`1 source)
		System.Action`2<System.Int32,System.Int32> action4 = new System.Action`2<System.Int32,System.Int32>()

		action4..ctor(enumeratorInstance, {'<Init_CustomSettings>b__6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.CustomGameSettings_Selector customGameSettings_Selector3 = this.AddSelector()
		ProjectM.ServerGameSettings serverGameSettings6 = enumeratorInstance.sgs
		System.Single pvPVampireRespawnModifier = serverGameSettings.PvPVampireRespawnModifier
		System.Single pvPVampireRespawnModifier2 = serverGameSettings6.PvPVampireRespawnModifier
		System.Action`1<System.Single> action5 = new System.Action`1<System.Single>()

		action5..ctor(enumeratorInstance, {'<Init_CustomSettings>b__7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local84 = 0

		ProjectM.UI.CustomGameSettings_Slider customGameSettings_Slider = this.AddSlider("PvPVampireRespawnModifier", local84, 5, pvPVampireRespawnModifier, pvPVampireRespawnModifier2, local86, local85, action5) //(String identifier, Single sliderMinValue, Single sliderMaxValue, Single defValue, Single initValue, Int32 decimals, Boolean wholeNumbers, Action`1 onValueChange)
		ProjectM.ServerGameSettings serverGameSettings7 = enumeratorInstance.sgs
		System.Boolean canLootEnemyContainers = serverGameSettings.CanLootEnemyContainers
		System.Boolean canLootEnemyContainers2 = serverGameSettings7.CanLootEnemyContainers
		System.Action`1<System.Boolean> action6 = new System.Action`1<System.Boolean>()

		action6..ctor(enumeratorInstance, {'<Init_CustomSettings>b__8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.UI.CustomGameSettings_Checkbox customGameSettings_Checkbox2 = this.AddCheckbox("CanLootEnemyContainers", canLootEnemyContainers, canLootEnemyContainers2, action6) //(String identifier, Boolean defValue, Boolean initValue, Action`1 onValueChange)
		ProjectM.ServerGameSettings serverGameSettings8 = enumeratorInstance.sgs
		GameBalanceSettingsMapping settingsLocalizationMapping6 = this.SettingsLocalizationMapping
		System.Collections.Generic.List`1<GameBalanceSettingsMapping/PlayerDamageModeMapping> playerDamageNames = settingsLocalizationMapping6.PlayerDamageNames
		System.Func`2<GameBalanceSettingsMapping/PlayerDamageModeMapping,StunLocalization.LocalizationKey> <>9__118_9 = ProjectM.UI.PlayHostMenuView/<>c.<>9__118_9

		if (<>9__118_9 != 0)
            goto INSN_18083ADAE
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryGetVBloodUnitSetting(ProjectM.ServerGameSettings gameSetting, System.Int32 vBloodId, ProjectM.VBloodUnitSetting& setting)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings = gameSetting.VBloodUnitSettings
		System.Int32 _size = vBloodUnitSettings._size

		if (local5 < _size)
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = vBloodUnitSettings._items
		     local10 = _items[]

		    if ("{il2cpp array field local10->}" != vBloodId)
		        local4 += 1
		         += 8
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings2 = gameSetting.VBloodUnitSettings
		    setting. = _items
		    System.Int64 local12 = 1
		    return local12
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void AddOrSetVBloodUnitSetting(ProjectM.ServerGameSettings gameSetting, ProjectM.VBloodUnitSetting setting, System.Int32 defaultLevel)
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings = gameSetting.VBloodUnitSettings
		System.Int32 _size = vBloodUnitSettings._size
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings2 = gameSetting.VBloodUnitSettings
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vBloodUnitSettings2._items
		 local9 = _items[]
		System.Int32 unitId = setting.UnitId

		if ("{il2cpp array field local9->}" != unitId)
		    System.Byte unitLevel = setting.UnitLevel

		    if (defaultLevel == unitLevel)

		        if (setting.DefaultUnlocked != False)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings3 = gameSetting.VBloodUnitSettings

		        vBloodUnitSettings3.Add(setting) //(T item)
		    endif
            
		    return
		endif
        
		System.Byte unitLevel2 = setting.UnitLevel

		if (unitLevel2 != defaultLevel)
            goto INSN_180836F2D
        endif

		if (setting.DefaultUnlocked != False)
            goto INSN_180836F2D
        endif
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings4 = gameSetting.VBloodUnitSettings

		vBloodUnitSettings4.RemoveAt(_size) //(Int32 index)

		INSN_180836F2D:
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings5 = gameSetting.VBloodUnitSettings

		vBloodUnitSettings5.set_Item(_size, setting) //(Int32 index, T value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void UpdateShowPlayerInteractionConditionals()
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit

		if (_ServerGameSettings_Edit.CastleDamageMode != constant2)
		else
		    System.Boolean local4 = _ServerGameSettings_Edit.GameModeType == constant4
		endif
        
		ProjectM.UI.CustomGameSettings_FromToTime _CastlePvPWeekdayFromToTime = this._CastlePvPWeekdayFromToTime

		StunShared.UI.UIHelper.SetActive(_CastlePvPWeekdayFromToTime, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_FromToTime _CastlePvPWeekendFromToTime = this._CastlePvPWeekendFromToTime

		StunShared.UI.UIHelper.SetActive(_CastlePvPWeekendFromToTime, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.ServerGameSettings _ServerGameSettings_Edit2 = this._ServerGameSettings_Edit

		if (_ServerGameSettings_Edit2.CastleDamageMode != constant6)
            goto INSN_180842723
        endif

		INSN_180842723:
		System.Boolean local10 = _ServerGameSettings_Edit2.GameModeType == constant8
		ProjectM.UI.CustomGameSettings_Selector _CastleHeartDamageModeSelector = this._CastleHeartDamageModeSelector
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_CastleHeartDamageModeSelector, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Slider _CastleSiegeTimerSlider = this._CastleSiegeTimerSlider
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_CastleSiegeTimerSlider, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Slider _CastleUnderAttackTimerSlider = this._CastleUnderAttackTimerSlider
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_CastleUnderAttackTimerSlider, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Selector _SiegeWeaponHealthSelector = this._SiegeWeaponHealthSelector
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_SiegeWeaponHealthSelector, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Slider _CastleSiegeTimerSlider2 = this._CastleSiegeTimerSlider
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_CastleSiegeTimerSlider2, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Slider _CastleUnderAttackTimerSlider2 = this._CastleUnderAttackTimerSlider
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_CastleUnderAttackTimerSlider2, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Checkbox _ShowSiegeWeaponMapIconCheckbox = this._ShowSiegeWeaponMapIconCheckbox
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_ShowSiegeWeaponMapIconCheckbox, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Checkbox _AnnounceSiegeWeaponSpawnCheckbox = this._AnnounceSiegeWeaponSpawnCheckbox
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_AnnounceSiegeWeaponSpawnCheckbox, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Checkbox _FreeCastleClaimCheckbox = this._FreeCastleClaimCheckbox
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_FreeCastleClaimCheckbox, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Checkbox _FreeCastleDestroyCheckbox = this._FreeCastleDestroyCheckbox
		local4 = local10

		StunShared.UI.UIHelper.SetActive(_FreeCastleDestroyCheckbox, local4) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.ServerGameSettings _ServerGameSettings_Edit3 = this._ServerGameSettings_Edit
		ProjectM.GameModeType gameModeType = _ServerGameSettings_Edit3.GameModeType
		ProjectM.UI.CustomGameSettings_Selector _PlayerPvPDamageModeSelector = this._PlayerPvPDamageModeSelector
		System.Boolean local34 = gameModeType == constant10

		StunShared.UI.UIHelper.SetActive(_PlayerPvPDamageModeSelector, local34) //(MonoBehaviour behaviour, Boolean isActive)

		if (gameModeType == constant11)
            goto INSN_180842828
        endif

		INSN_180842828:
		ProjectM.ServerGameSettings _ServerGameSettings_Edit4 = this._ServerGameSettings_Edit
		System.Boolean local37 = _ServerGameSettings_Edit4.PlayerDamageMode == constant13
		ProjectM.UI.CustomGameSettings_FromToTime _PlayerPvPWeekdayFromToTime = this._PlayerPvPWeekdayFromToTime

		StunShared.UI.UIHelper.SetActive(_PlayerPvPWeekdayFromToTime, local37) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_FromToTime _PlayerPvPWeekendFromToTime = this._PlayerPvPWeekendFromToTime

		if (gameModeType != constant14)
            goto INSN_18084286F
        endif
		ProjectM.ServerGameSettings _ServerGameSettings_Edit5 = this._ServerGameSettings_Edit
		System.Boolean local42 = _ServerGameSettings_Edit5.PlayerDamageMode == gameModeType

		INSN_18084286F:
		local37 = local42

		StunShared.UI.UIHelper.SetActive(_PlayerPvPWeekendFromToTime, local37) //(MonoBehaviour behaviour, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void IndexToDayLength(ProjectM.GameTimeModifiers sgsGTM, System.Int32 index, ProjectM.GameTimeModifiers[] dayTimes, System.Int32 defaultIndex)
		ProjectM.GameTimeModifiers gameTimeModifiers = dayTimes[]
		System.Byte dayStartHour = gameTimeModifiers.DayStartHour
		sgsGTM.DayStartHour = dayStartHour
		System.Byte dayStartMinute = gameTimeModifiers.DayStartMinute
		sgsGTM.DayStartMinute = dayStartMinute
		System.Byte dayEndHour = gameTimeModifiers.DayEndHour
		sgsGTM.DayEndHour = dayEndHour
		System.Byte dayEndMinute = gameTimeModifiers.DayEndMinute
		sgsGTM.DayEndMinute = dayEndMinute
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Int32 DayLengthToIndex(ProjectM.GameTimeModifiers gtm, ProjectM.GameTimeModifiers[] a, System.Int32 defaultIndex)
		ulong local4 = 0
		System.Int32 length = a.Length

		while (local4 < length)
		    ProjectM.GameTimeModifiers gameTimeModifiers = a[local4]
		    System.Byte dayStartHour = gameTimeModifiers.DayStartHour

		    if (gtm.DayStartHour == dayStartHour)
		        System.Byte dayStartMinute = gameTimeModifiers.DayStartMinute

		        if (gtm.DayStartMinute == dayStartMinute)
		            System.Byte dayEndHour = gameTimeModifiers.DayEndHour

		            if (gtm.DayEndHour == dayEndHour)
		                System.Byte dayEndMinute = gameTimeModifiers.DayEndMinute

		                if (gtm.DayEndMinute == dayEndMinute)
                            goto INSN_1808391CE
                        endif
		            endif
                    
		            local4 += 1
		        endwhile
                
		        goto INSN_1808391D6
                
		        return local4

		        INSN_1808391D6:
		        return defaultIndex
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.PlayHostMenuView/DayLength SecondsToDayLength(System.Single duration)
		System.Single[] _DayLengths = this._DayLengths
		ulong local3 = 0
		System.Int32 1 = 1
		System.Int32 length = _DayLengths.Length

		if (local3 < length)
		    System.Single single = _DayLengths[local3]
		    local3 += 1
		endif
        
		return 1
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Single DayLengthToSeconds(ProjectM.UI.PlayHostMenuView/DayLength dayLength)
		System.Single[] _DayLengths = this._DayLengths
		System.Int32 length = _DayLengths.Length

		if (dayLength < length)
		    System.Int32 local4 = dayLength.value__
		    System.Single single = _DayLengths[local4]
		    return single
		endif
        
		return constant4
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void ClearCustomSettings()
		ulong local2 = 0
		UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode

		UnityEngine.Transform transform = customSettingsNode.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (local2 < local8)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_1808390C1
        endif

		if (local2 >= local10)
            goto INSN_180838FB7
        endif
		local2 += local2
		local2 += 1

		INSN_180838FB7:
		  = local2.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_180839041
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local2 += 312
		local2 += constant15
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local2 += 328
		local2 += constant15

		INSN_180839041:
		ulong local13 = 0

		if (local2 == 0)
            goto INSN_18083911A
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_180839076
        endif

		INSN_180839076:
		ulong local15 = 0

		if (local2 == 0)
            goto INSN_180839112
        endif

		UnityEngine.GameObject gameObject = local2.gameObject

		UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endwhile
    
		goto INSN_180839127
    

		if (local2 == 0)
        goto INSN_1808390FD
    endif

		INSN_1808390FD:

		if (local19 != 0)
        goto INSN_18083912D
    endif
		return

		INSN_180839112:

		INSN_18083911A:
		throw new System.NullReferenceException()

		INSN_180839127:
		throw new System.NullReferenceException()

		INSN_18083912D:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void SwitchView(ProjectM.UI.PlayHostMenuView/ViewState state)
		System.Int32 local2 = state.value__
		UnityEngine.RectTransform hostSelectNode = this.HostSelectNode
		System.Boolean local4 = state == 1

		StunShared.UI.UIHelper.SetActive(hostSelectNode, local4) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform hostSavedNode = this.HostSavedNode
		System.Boolean local7 = local2 == 2

		StunShared.UI.UIHelper.SetActive(hostSavedNode, local7) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform hostNewNode = this.HostNewNode
		System.Boolean local10 = local2 == 3

		StunShared.UI.UIHelper.SetActive(hostNewNode, local10) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform advancedSettingsNode = this.AdvancedSettingsNode
		System.Boolean local13 = local2 == 4

		StunShared.UI.UIHelper.SetActive(advancedSettingsNode, local13) //(RectTransform transform, Boolean isActive)
		System.Int32 local15 = local2 - 1

		if (local15 != 0)

		    if (local15 == 0)
                goto INSN_1808415F0
            endif

		    if (local15 == 0)
                goto INSN_1808415E4
            endif

		    if (local15 == 1)

		        this.Init_CustomSettings()
		    endif
            
		    this._CurrentViewState = local2
		    return

		    INSN_1808415E4:

		    .Init_HostNewServer()

		    INSN_1808415F0:
		    ulong local18 = 0

		    System.Collections.Generic.List`1<ProjectM.SaveFileData> serversWithSaves = ProjectM.ServerRuntimeSettings.GetServersWithSaves()
		    System.Comparison`1<ProjectM.SaveFileData> <>9__108_0 = ProjectM.UI.PlayHostMenuView/<>c.<>9__108_0

		    if (<>9__108_0 != 0)
                goto INSN_180841706
            endif
		    ProjectM.UI.PlayHostMenuView/<>c <>c = ProjectM.UI.PlayHostMenuView/<>c.<>9
		    System.Comparison`1<ProjectM.SaveFileData> comparison = new System.Comparison`1<ProjectM.SaveFileData>()

		    comparison..ctor(<>c, {'<Init_HostSavedServer>b__108_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.PlayHostMenuView/<>c.<>9 = comparison

		    INSN_180841706:

		    .Sort(comparison) //(Comparison`1 comparison)
		    . = 4294967295
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void AddHeader1(StunLocalization.LocalizationKey textKey)
		UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		ProjectM.UI.CustomGameSettings_Label label1Prefab = this.Label1Prefab

		ProjectM.UI.CustomGameSettings_Label customGameSettings_Label = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Label>(label1Prefab, customSettingsNode) //(T prefab, RectTransform anchor)

		customGameSettings_Label.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void AddHeader2(StunLocalization.LocalizationKey textKey)
		UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		ProjectM.UI.CustomGameSettings_Label label2Prefab = this.Label2Prefab

		ProjectM.UI.CustomGameSettings_Label customGameSettings_Label = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Label>(label2Prefab, customSettingsNode) //(T prefab, RectTransform anchor)

		customGameSettings_Label.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_Label AddHeader3(StunLocalization.LocalizationKey textKey)
		UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		ProjectM.UI.CustomGameSettings_Label label3Prefab = this.Label3Prefab

		ProjectM.UI.CustomGameSettings_Label customGameSettings_Label = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Label>(label3Prefab, customSettingsNode) //(T prefab, RectTransform anchor)

		customGameSettings_Label.Initialize()
		return customGameSettings_Label
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_Checkbox AddCheckbox(System.String identifier, System.Boolean defValue, System.Boolean initValue, System.Action`1<System.Boolean> onValueChange)
		ulong local5 = 0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass134_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass134_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = 0
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = defValue
		enumeratorInstance.initValue = initValue
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local5) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		    ProjectM.UI.CustomGameSettings_Checkbox checkboxPrefab = this.CheckboxPrefab

		    ProjectM.UI.CustomGameSettings_Checkbox customGameSettings_Checkbox = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Checkbox>(checkboxPrefab, customSettingsNode) //(T prefab, RectTransform anchor)
		    enumeratorInstance.entry = customGameSettings_Checkbox
		    ProjectM.UI.CustomGameSettings_Checkbox entry = enumeratorInstance.entry
		    ulong local15 = 0

		    ..ctor(local5) //(T value)
		    System.Boolean defValue = enumeratorInstance.defValue
		    System.Boolean initValue = enumeratorInstance.initValue
		    System.Action`1<System.Boolean> action = new System.Action`1<System.Boolean>()

		    action..ctor(enumeratorInstance, {'<AddCheckbox>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    entry.Initialize(local5, local15, defValue, initValue, action) //(LocalizationKey textKey, Nullable`1 tooltipKey, Boolean defValue, Boolean initValue, Action`1 onValueChange)
		    ProjectM.UI.CustomGameSettings_Checkbox entry2 = enumeratorInstance.entry
		    return entry2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_FromToTime AddFromToTime(System.String identifier, ProjectM.StartEndTimeData defValue, ProjectM.StartEndTimeData initValue, System.Action`1<ProjectM.StartEndTimeData> onValueChange)
		ulong local5 = 0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass135_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass135_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = 0
		enumeratorInstance.<>4__this = this
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local5) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		    ProjectM.UI.CustomGameSettings_FromToTime fromToTimePrefab = this.FromToTimePrefab

		    ProjectM.UI.CustomGameSettings_FromToTime customGameSettings_FromToTime = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_FromToTime>(fromToTimePrefab, customSettingsNode) //(T prefab, RectTransform anchor)
		    ulong local14 = 0

		    ..ctor(local5) //(T value)
		    System.Action`1<ProjectM.StartEndTimeData> action = new System.Action`1<ProjectM.StartEndTimeData>()

		    action..ctor(enumeratorInstance, {'<AddFromToTime>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    customGameSettings_FromToTime.Initialize(local5, local14, defValue, initValue, action) //(LocalizationKey textKey, Nullable`1 tooltipKey, StartEndTimeData defValue, StartEndTimeData initValue, Action`1 onValueChange)
		    return customGameSettings_FromToTime
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_Slider AddSlider(System.String identifier, System.Single sliderMinValue, System.Single sliderMaxValue, System.Single defValue, System.Single initValue, System.Int32 decimals, System.Boolean wholeNumbers, System.Action`1<System.Single> onValueChange)
		ulong local9 = 0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass136_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass136_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = 0
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = 0
		enumeratorInstance.initValue = 0
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local9) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		    ProjectM.UI.CustomGameSettings_Slider sliderPrefab = this.SliderPrefab

		    ProjectM.UI.CustomGameSettings_Slider customGameSettings_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Slider>(sliderPrefab, customSettingsNode) //(T prefab, RectTransform anchor)
		    enumeratorInstance.entry = customGameSettings_Slider
		    ProjectM.UI.CustomGameSettings_Slider entry = enumeratorInstance.entry
		    ulong local19 = 0

		    ..ctor(local9) //(T value)
		    System.Single defValue = enumeratorInstance.defValue
		    System.Single initValue = enumeratorInstance.initValue
		    System.Action`1<System.Single> action = new System.Action`1<System.Single>()

		    action..ctor(enumeratorInstance, {'<AddSlider>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    sliderMaxValue = sliderMinValue

		    entry.Initialize()
		    ProjectM.UI.CustomGameSettings_Slider entry2 = enumeratorInstance.entry
		    return entry2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void AddSlider(System.String identifier, System.Int32 value, System.Single sliderMinValue, System.Single sliderMaxValue, System.Single defValue, System.Single initValue, System.Int32 decimals, System.Boolean wholeNumbers, System.Action`1<System.Single> onValueChange)
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass137_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass137_0()
		ulong local12 = 0

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = local12
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = 
		enumeratorInstance.initValue = 
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping()

		if (boolean != False)
		    UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		    ProjectM.UI.CustomGameSettings_Slider sliderPrefab = this.SliderPrefab

		    ProjectM.UI.CustomGameSettings_Slider customGameSettings_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Slider>(sliderPrefab, customSettingsNode) //(T prefab, RectTransform anchor)
		    enumeratorInstance.entry = customGameSettings_Slider

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    System.String format = localizedKeyValue.FloatValue.Format

		    [instruction error - managed method being called is null]
		    ProjectM.UI.CustomGameSettings_Slider entry = enumeratorInstance.entry

		    ..ctor()
		    System.Single defValue = enumeratorInstance.defValue
		    System.Single initValue = enumeratorInstance.initValue
		    System.Action`1<System.Single> action = new System.Action`1<System.Single>()

		    action..ctor(enumeratorInstance, {'<AddSlider>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    entry.Initialize()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_Selector AddSelector(System.String identifier, System.Int32 defValue, System.Int32 initValue, System.Collections.Generic.List`1<StunLocalization.LocalizationKey> keys, System.Boolean loopAround, System.Boolean useIndexIndicator, System.Action`2<System.Int32,System.Int32> onValueChange)
		System.Func`2<StunLocalization.LocalizationKey,System.String> <>9__138_0 = ProjectM.UI.PlayHostMenuView/<>c.<>9__138_0

		if (<>9__138_0 == 0)
		    ProjectM.UI.PlayHostMenuView/<>c <>c = ProjectM.UI.PlayHostMenuView/<>c.<>9
		    System.Func`2<StunLocalization.LocalizationKey,System.String> func = new System.Func`2<StunLocalization.LocalizationKey,System.String>()

		    func..ctor(<>c, {'<AddSelector>b__138_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 104
		    ProjectM.UI.PlayHostMenuView/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationKey> iEnumerable = System.Linq.Enumerable.Select<StunLocalization.LocalizationKey, System.String>()

		System.Collections.Generic.List`1<System.String> list = System.Linq.Enumerable.ToList<System.String>(iEnumerable) //(IEnumerable`1 source)

		ProjectM.UI.CustomGameSettings_Selector customGameSettings_Selector = this.AddSelector()
		return customGameSettings_Selector



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	ProjectM.UI.CustomGameSettings_Selector AddSelector(System.String identifier, System.Int32 defValue, System.Int32 initValue, System.Collections.Generic.List`1<System.String> keys, System.Boolean loopAround, System.Boolean useIndexIndicator, System.Action`2<System.Int32,System.Int32> onValueChange)
		ulong local8 = 0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass139_0 enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c__DisplayClass139_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = 0
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = defValue
		enumeratorInstance.initValue = initValue
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local8) //(String identifier, SettingMapping& mapping)

		if (boolean != False)

		    if (enumeratorInstance.initValue < 0)
		        enumeratorInstance.initValue = 0
		    endif
            
		    UnityEngine.RectTransform customSettingsNode = this.CustomSettingsNode
		    ProjectM.UI.CustomGameSettings_Selector selectorPrefab = this.SelectorPrefab

		    ProjectM.UI.CustomGameSettings_Selector customGameSettings_Selector = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.CustomGameSettings_Selector>(selectorPrefab, customSettingsNode) //(T prefab, RectTransform anchor)
		    enumeratorInstance.entry = customGameSettings_Selector
		    ProjectM.UI.CustomGameSettings_Selector entry = enumeratorInstance.entry
		    ulong local18 = 0

		    ..ctor(local8) //(T value)
		    System.Int32 initValue = enumeratorInstance.initValue
		    System.Action`2<System.Int32,System.Int32> action = new System.Action`2<System.Int32,System.Int32>()

		    action..ctor(enumeratorInstance, {'<AddSelector>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    entry.Initialize()
		    ProjectM.UI.CustomGameSettings_Selector entry2 = enumeratorInstance.entry
		    return entry2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CheckForSettingsChanges()
		ProjectM.UI.SimpleStunButton saveSettingsButton = this.SaveSettingsButton
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		ulong local4 = 0

		System.String string = _ServerGameSettings.ToJsonString(local4, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit
		ulong local8 = 0

		System.String string2 = _ServerGameSettings_Edit.ToJsonString(local8, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		System.Boolean boolean = string.Equals(string2) //(String value)
		System.Boolean local12 = boolean == False

		saveSettingsButton.interactable = local12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void ServerNameInputField_OnValueChanged(System.String text)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    TMPro.TMP_InputField serverNameInputField = this.ServerNameInputField

		    serverNameInputField.SetTextWithoutNotify()
		endif
        

		this.CheckStartNewButton()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void PasswordInputField_OnValueChanged(System.String text)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    TMPro.TMP_InputField passwordInputField = this.PasswordInputField

		    passwordInputField.SetTextWithoutNotify()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void ServerDescriptionInputField_OnValueChanged(System.String text)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void MaxUsersInputField_OnValueChanged(System.String text)

		this.CheckStartNewButton()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CheckStartNewButton()
		TMPro.TMP_InputField serverNameInputField = this.ServerNameInputField
		System.String m_Text = serverNameInputField.m_Text

		System.String string = m_Text.Trim()

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(string) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Int32 m_stringLength = string.m_stringLength

		    if (m_stringLength <= 61)
		    else
		        ulong local10 = 0
		    endif
            
		    ProjectM.UI.CustomGameSettings_Slider maxUsersSlider = this.MaxUsersSlider
		    TMPro.TMP_InputField valueField = maxUsersSlider.ValueField
		    System.String m_Text2 = valueField.m_Text

		    System.String string2 = m_Text2.Trim()

		    System.Boolean boolean = System.Int32.TryParse()

		    if (boolean == False)
                goto INSN_180838E19
            endif
		    System.UInt64 local18 = local2 - 1

		    if (local18 > 59)
                goto INSN_180838E19
            endif

		    UnityEngine.PlayerPrefs.SetInt("ServerHostMaxUsers", local2) //(String key, Int32 value)

		    INSN_180838E19:

		    UnityEngine.Debug.LogError("Invalid Max Users Value!") //(Object message)
		    ProjectM.UI.SimpleStunButton hostNewButton = this.HostNewButton

		    hostNewButton.interactable = local10
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean CheckSaveNameOK(System.String saveName)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(saveName) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _ServerSaves = this._ServerSaves

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if (local3 != 0)
		              = local3.
		            System.Int32 3 = 3

		            System.Boolean boolean2 = .Equals(saveName, 3) //(String value, StringComparison comparisonType)

		            if (boolean2 != False)
		                ulong local14 = 0
		                local5 += 1
		            else
		                local5 += 1
		            endif
                    

		            .Dispose()

		            if (constant23 != 0)
                        goto INSN_180838C43
                    endif

		            if (local5 == 0)
                        goto INSN_180838C06
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 101)
                        goto INSN_180838C06
                    endif
		            return local4

		            INSN_180838C06:

		            System.Boolean isMatch = .IsMatch()
		            return isMatch
		        endif
                
		        ulong local19 = 0
		        return local19
		        throw new System.NullReferenceException()

		        INSN_180838C43:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean CheckServerNameOK(System.String name)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(name) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Int32 m_stringLength = name.m_stringLength

		    if (m_stringLength <= 61)
		        System.Int64 local5 = 1
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_Join()
		System.Int32 6 = 6

		ProjectM.UI.ViewManager.GoToView(6) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_HostNewServer()
		ulong local1 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()

		UnityEngine.PlayerPrefs.SetString("LastServerSaveName", string) //(String key, String value)
		ProjectM.UI.CustomGameSettings_Slider maxUsersSlider = this.MaxUsersSlider
		TMPro.TMP_InputField valueField = maxUsersSlider.ValueField
		System.String m_Text = valueField.m_Text

		System.Boolean boolean = System.Int32.TryParse()

		if (boolean != False)

		    if (string > 0)

		        UnityEngine.PlayerPrefs.SetInt()

		        System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(string) //(String saveName)
		        ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings

		        System.String string2 = System.IO.Path.Combine(combinedFullSavePath, "ServerGameSettings") //(String path1, String path2)
		        ulong local19 = 0
		        System.Int64 local21 = 1

		        _ServerGameSettings.SaveToPath(string2, local21, local19) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		        TMPro.TMP_InputField serverNameInputField = this.ServerNameInputField
		        System.String m_Text2 = serverNameInputField.m_Text

		        System.String string3 = m_Text2.Trim()
		        TMPro.TMP_InputField serverDescriptionInputField = this.ServerDescriptionInputField
		        System.String m_Text3 = serverDescriptionInputField.m_Text

		        System.String string4 = m_Text3.Trim()
		        TMPro.TMP_InputField passwordInputField = this.PasswordInputField
		        ProjectM.ServerHostSettings _ServerHostSettings = this._ServerHostSettings
		        System.String m_Text4 = passwordInputField.m_Text
		        _ServerHostSettings.Name = string3
		        ProjectM.ServerHostSettings _ServerHostSettings2 = this._ServerHostSettings
		        _ServerHostSettings2.Description = string4
		        ProjectM.ServerHostSettings _ServerHostSettings3 = this._ServerHostSettings
		        _ServerHostSettings3.MaxConnectedUsers = string4

		        [instruction error - managed method being called is null]

		        if (string4 == 0)
		            ProjectM.ServerHostSettings _ServerHostSettings4 = this._ServerHostSettings
		            _ServerHostSettings4.Password = m_Text4
		        endif
                
		        ProjectM.ServerHostSettings _ServerHostSettings5 = this._ServerHostSettings

		        System.String string5 = System.IO.Path.Combine(combinedFullSavePath, "ServerHostSettings") //(String path1, String path2)
		        ulong local40 = 0
		        System.Int64 local42 = 1

		        _ServerHostSettings5.SaveToPath(string5, local42, local40) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)

		        Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		        ProjectM.ServerHostSettings _ServerHostSettings6 = this._ServerHostSettings
		          = connectAddress.
		        System.String password = _ServerHostSettings6.Password

		        ..ctor(password) //(String source)

		        Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		          = fixedString512.

		        if (_ServerHostSettings6 != 0)
                    goto INSN_180840050
                endif

		        Unity.Collections.FixedString512 fixedString5122 = Unity.Collections.FixedString512.op_Implicit()
		          = fixedString5122.

		        if (_ServerHostSettings6 != 0)
                    goto INSN_1808400C0
                endif

		        ProjectM.UI.GameHelper.LaunchGame()
		        return
		    endif
            

		    UnityEngine.Debug.LogError("Invalid Max Users Value!") //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_HostSavedServer()
		System.Int32 _Selected = this._Selected
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _ServerSaves = this._ServerSaves

		if (_Selected < )
		    System.Int32 60 = 60

		    UnityEngine.PlayerPrefs.SetInt("ServerHostMaxUsers", 60) //(String key, Int32 value)
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _ServerSaves2 = this._ServerSaves
		    System.Int32 _Selected2 = this._Selected
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _ServerSaves2._items
		    T t = _items[_Selected2]
		      = .

		    System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath()

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		      = fixedString512.

		    if (t == 0)

		        Unity.Collections.FixedString512 fixedString5122 = Unity.Collections.FixedString512.op_Implicit()
		          = fixedString5122.

		        if (t != 0)
                    goto INSN_1808403A0
                endif

		        ProjectM.UI.GameHelper.LaunchGame()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_OpenAdvancedOptions()
		System.Int32 4 = 4

		this.SwitchView(4) //(ViewState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_CloseAdvancedOptions()
		System.Int32 3 = 3

		this.SwitchView(3) //(ViewState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_StartNewServer()
		System.Int32 3 = 3

		this.SwitchView(3) //(ViewState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_BackToMainMenu()
		System.Int32 17 = 17

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void GoBack()
		System.Int32 17 = 17

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void HostSelectBackButton_OnClick()
		System.Int32 17 = 17

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void HostNewBackButton_OnClick()
		ProjectM.UI.PlayHostMenuView/HostMode _HostMode = this._HostMode

		if (_HostMode == 0)

		    ProjectM.UI.ViewManager.GoToView()
		    return
		endif
        

		if (_HostMode != 1)
            goto INSN_1808392F3
        endif
		System.Int32 local4 = _HostMode.value__

		this.SwitchView()
		return

		INSN_1808392F3:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_OpenSavePresetPopup()

		System.Boolean boolean = this.TryCloseActivePopup()

		if (constant1 == 0)
		endif
        
		UnityEngine.RectTransform savePresetPopupNode = this.SavePresetPopupNode

		UnityEngine.GameObject gameObject = savePresetPopupNode.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField

		presetNameInputField.text = ""
		TMPro.TMP_InputField presetDescriptionInputField = this.PresetDescriptionInputField

		presetDescriptionInputField.text = ""
		TMPro.TMP_InputField presetNameInputField2 = this.PresetNameInputField
		ProjectM.UI.SimpleStunButton savePresetButton = this.SavePresetButton
		System.String m_Text = presetNameInputField2.m_Text

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		if (isNullOrWhiteSpace == False)
            goto INSN_18084060B
        endif

		INSN_18084060B:

		System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(m_Text) //(String value)
		System.Boolean local20 = isNullOrWhiteSpace2 == False

		savePresetButton.interactable = local20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void InitSavePresetPopup()

		if (constant1 == 0)
		endif
        
		UnityEngine.RectTransform savePresetPopupNode = this.SavePresetPopupNode

		UnityEngine.GameObject gameObject = savePresetPopupNode.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField

		presetNameInputField.text = ""
		TMPro.TMP_InputField presetDescriptionInputField = this.PresetDescriptionInputField

		presetDescriptionInputField.text = ""
		TMPro.TMP_InputField presetNameInputField2 = this.PresetNameInputField
		ProjectM.UI.SimpleStunButton savePresetButton = this.SavePresetButton
		System.String m_Text = presetNameInputField2.m_Text

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		if (isNullOrWhiteSpace == False)
            goto INSN_180839994
        endif

		INSN_180839994:

		System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(m_Text) //(String value)
		System.Boolean local18 = isNullOrWhiteSpace2 == False

		savePresetButton.interactable = local18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CheckSavePresetButton()
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField
		ProjectM.UI.SimpleStunButton savePresetButton = this.SavePresetButton
		System.String m_Text = presetNameInputField.m_Text

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		if (isNullOrWhiteSpace != False)
		else

		    System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(m_Text) //(String value)
		    System.Boolean local10 = isNullOrWhiteSpace2 == False
		endif
        

		savePresetButton.interactable = local10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnValueChange_PresetNameInputField(System.String newValue)
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField
		ProjectM.UI.SimpleStunButton savePresetButton = this.SavePresetButton
		System.String m_Text = presetNameInputField.m_Text

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		if (isNullOrWhiteSpace != False)
		else

		    System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(m_Text) //(String value)
		    System.Boolean local11 = isNullOrWhiteSpace2 == False
		endif
        

		savePresetButton.interactable = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_OpenLoadPresetPopup()

		System.Boolean boolean = this.TryCloseActivePopup()
		UnityEngine.RectTransform loadPresetPopupNode = this.LoadPresetPopupNode

		UnityEngine.GameObject gameObject = loadPresetPopupNode.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)

		this.RefreshPresetList()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_SaveSettings()
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit

		System.Object object = _ServerGameSettings_Edit.Clone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local5 = 0
		endif
        
		this._ServerGameSettings = object

		this.Init_CustomSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void InitLoadPresetPopup()
		UnityEngine.RectTransform loadPresetPopupNode = this.LoadPresetPopupNode

		UnityEngine.GameObject gameObject = loadPresetPopupNode.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)

		this.RefreshPresetList()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void RefreshPresetList()
		ulong local1 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string = System.IO.Path.Combine(streamingAssetsPath, "ServerSettingsPresets") //(String path1, String path2)
		ulong local5 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string2 = System.IO.Path.Combine(persistentDataPath, "ServerSettingsPresets") //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string2) //(String path)

		if (boolean == False)

		    System.String userPresetsPath = this.UserPresetsPath

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(userPresetsPath) //(String path)
		endif
        
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntries = this._PresetEntries
		ProjectM.GameModeType gameModeType = _ServerGameSettings.GameModeType

		_PresetEntries.Clear()
		ulong local19 = 0

		this.SetSelectedPresetEntry(local19) //(SavedServerSettingsPresetEntry entry)
		StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntriesCache = this._PresetEntriesCache

		_PresetEntriesCache.StartUpdate()
		ulong local21 = 0

		System.String persistentDataPath2 = UnityEngine.Application.persistentDataPath

		System.String string3 = System.IO.Path.Combine(persistentDataPath2, "ServerSettingsPresets") //(String path1, String path2)
		ulong local25 = 0

		..ctor(gameModeType) //(T value)
		ulong local26 = 0

		this.LoadPresetsFromPath(string3, local26, local25) //(String path, ServerSettingsPresetType presetType, Nullable`1 gameMode)
		ulong local27 = 0

		System.String persistentDataPath3 = UnityEngine.Application.persistentDataPath

		System.String string4 = System.IO.Path.Combine(persistentDataPath3, "ServerSettingsPresets") //(String path1, String path2)

		..ctor(gameModeType) //(T value)

		this.LoadPresetsFromPath()
		StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntriesCache2 = this._PresetEntriesCache

		_PresetEntriesCache2.EndUpdate()
		UnityEngine.UI.ScrollRect loadPresetsScrollRect = this.LoadPresetsScrollRect
		UnityEngine.UI.Scrollbar m_VerticalScrollbar = loadPresetsScrollRect.m_VerticalScrollbar
		System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntries2 = this._PresetEntries
		System.Int32 _size = _PresetEntries2._size
		_size += 18446744073709551609
		ulong local38 = 0

		System.Int32 int32 = UnityEngine.Mathf.Max(_size, local38) //(Int32 a, Int32 b)

		m_VerticalScrollbar.numberOfSteps = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void LoadPresetsFromPath(System.String path, ProjectM.UI.ServerSettingsPresetType presetType, System.Nullable`1<ProjectM.GameModeType> gameMode)
		System.Int32 local5 = presetType.value__
		ulong local6 = 0

		if (constant19 != 0)

		    System.String[] files = System.IO.Directory.GetFiles(path, "*.json") //(String path, String searchPattern)

		    if (files != 0)

		        if (files.Length != local6)

		            while (local6 < files.Length)
		                System.String string = files[local6]
		                ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate = new ProjectM.ServerGameSettingsTemplate()

		                serverGameSettingsTemplate..ctor(string) //(String path)
		                ProjectM.ServerGameSettings settings = serverGameSettingsTemplate.Settings

		                if (constant23 != 0)
		                    System.Boolean local13 = settings.GameModeType == gameMode

		                    if (gameMode == local13)
                                goto INSN_18083F7E7
                            endif
		                endif
                        
		                StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntriesCache = this._PresetEntriesCache
		                ulong local15 = 0

		                System.Boolean element = _PresetEntriesCache.GetElement(local6, local15) //(T& element, Int32 index)

		                local6.Init()
		                System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> action = new System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		                action..ctor(this, {'OnPresetEntrySelected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                System.Int32 152 = 152
		                System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> action2 = new System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		                action2..ctor(this, {'OnPresetEntryDeleteClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                System.Int32 160 = 160
		                System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntries = this._PresetEntries

		                _PresetEntries.Add(local6) //(T item)

		                INSN_18083F7E7:
		                local6 += 1
		            endwhile
                    
		        else
		            GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		            System.Collections.Generic.List`1<GameBalanceSettingsMapping/SettingPreset> settingPresets = settingsLocalizationMapping.SettingPresets
		            System.Int32 _size = settingPresets._size

		            if (local6 < _size)
		                ulong local24 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = settingPresets._items
		                System.Int32 0 = 0
		                T t = _items[]
		                T t2 = _items[]

		                System.Boolean boolean = UnityEngine.Object.op_Equality()

		                if (boolean == False)

		                    [instruction error - managed method being called is null]

		                    ProjectM.ServerGameSettings serverGameSettings = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.ServerGameSettings>()
		                    System.Boolean local33 = serverGameSettings.GameModeType == gameMode

		                    if (gameMode != local33)
		                        ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate2 = new ProjectM.ServerGameSettingsTemplate()

		                        serverGameSettingsTemplate2..ctor()

		                        System.String string2 = StunLocalization.Localization.Get()
		                        serverGameSettingsTemplate2.Name = string2

		                        System.String string3 = StunLocalization.Localization.Get()
		                        serverGameSettingsTemplate2.Description = string3
		                        serverGameSettingsTemplate2.Settings = serverGameSettings
		                        StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntriesCache2 = this._PresetEntriesCache
		                        ulong local43 = 0

		                        System.Boolean element2 = _PresetEntriesCache2.GetElement(local6, local43) //(T& element, Int32 index)
		                        System.String empty = System.String.Empty
		                        ulong local46 = 0

		                        local6.Init(empty, serverGameSettingsTemplate2, local46) //(String fullFilePath, ServerGameSettingsTemplate template, ServerSettingsPresetType presetType)
		                        System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> action3 = new System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		                        action3..ctor(this, {'OnPresetEntrySelected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                        System.Int32 152 = 152
		                        System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> action4 = new System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		                        action4..ctor(this, {'OnPresetEntryDeleteClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                        System.Int32 160 = 160
		                        System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntries2 = this._PresetEntries

		                        _PresetEntries2.Add(local6) //(T item)
		                    endif
                            
		                    local6 += 1
		                endif
                        

		                UnityEngine.Debug.LogException(local6) //(Exception exception)
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryLoadPresetbyFileName(System.String fileName, ProjectM.UI.ServerSettingsPresetType presetType)
		System.Int32 local3 = presetType.value__
		ulong local4 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ServerSettingsPresets") //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string) //(String path)

		if (boolean == False)

		    System.String userPresetsPath = this.UserPresetsPath

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(userPresetsPath) //(String path)
		endif
        

		if (local3 != 0)
            goto INSN_1808421F6
        endif
		ulong local14 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string2 = System.IO.Path.Combine(streamingAssetsPath, "ServerSettingsPresets") //(String path1, String path2)

		INSN_1808421F6:

		if (streamingAssetsPath != 1)
            goto INSN_18084231E
        endif

		System.String userPresetsPath2 = this.UserPresetsPath

		System.String[] files = System.IO.Directory.GetFiles(userPresetsPath2, "*.json") //(String path, String searchPattern)

		if (files == 0)
            goto INSN_18084231A
        endif

		if (files.Length == 0)
            goto INSN_18084231A
        endif
		ulong local22 = 0
		System.Int32 length = files.Length

		if (local22 >= length)
            goto INSN_18084231A
        endif
		System.String string3 = files[local22]

		System.String fileName = System.IO.Path.GetFileName(string3) //(String path)
		System.Int32 2 = 2

		System.Boolean boolean2 = fileName.Equals(fileName, 2) //(String value, StringComparison comparisonType)

		if (boolean2 != False)
            goto INSN_1808422A6
        endif
		local22 += 1

		INSN_1808422A6:
		ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate = new ProjectM.ServerGameSettingsTemplate()

		serverGameSettingsTemplate..ctor(string3) //(String path)
		ProjectM.ServerGameSettings settings = serverGameSettingsTemplate.Settings

		System.Object object = settings.Clone()
		this._ServerGameSettings = object
		return True

		INSN_18084231A:

		INSN_18084231E:

		UnityEngine.Debug.LogWarning("Unknown ServerSettingsPresetType! Not loading any Preset!") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnPresetEntrySelected(ProjectM.UI.SavedServerSettingsPresetEntry entry)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> _PresetEntries = this._PresetEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(entry, local2) //(Object x, Object y)

		    if (boolean2 != False)

		        local2.Deselect()
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_180840AA4
            endif

		    .SetSelectedPresetEntry()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180840AA4:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnPresetEntryDeleteClicked(ProjectM.UI.SavedServerSettingsPresetEntry entry)
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode, True) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		TMPro.TMP_Text deletePresetName = this.DeletePresetName

		System.String id = deletePresetName.id
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void InitDeletePrefabSubPopup()
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode, True) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		TMPro.TMP_Text deletePresetName = this.DeletePresetName

		System.String id = deletePresetName.id
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void SetSelectedPresetEntry(ProjectM.UI.SavedServerSettingsPresetEntry entry)
		this._SelectedPresetEntry = entry
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(entry, local3) //(Object x, Object y)

		if (boolean != False)
		else
		endif
        
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(entry, local7) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180841341
        endif

		INSN_180841341:
		TMPro.TMP_Text presetName = this.PresetName

		presetName.text = ""
		TMPro.TMP_Text presetDescription = this.PresetDescription

		presetDescription.text = ""
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		ulong local14 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_SelectedPresetEntry, local14) //(Object x, Object y)
		ProjectM.UI.SimpleStunButton loadPresetButton = this.LoadPresetButton

		loadPresetButton.interactable = boolean3
		TMPro.TMP_Text noPresetSelectedText = this.NoPresetSelectedText

		UnityEngine.GameObject gameObject = noPresetSelectedText.gameObject
		System.Boolean local21 = boolean3 == False

		StunShared.UI.UIHelper.SetActive(gameObject, local21) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CheckLoadButton()
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedPresetEntry, local3) //(Object x, Object y)
		ProjectM.UI.SimpleStunButton loadPresetButton = this.LoadPresetButton

		loadPresetButton.interactable = boolean
		TMPro.TMP_Text noPresetSelectedText = this.NoPresetSelectedText

		UnityEngine.GameObject gameObject = noPresetSelectedText.gameObject
		System.Boolean local10 = boolean == False

		StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void AdvancedSettingsBackButton_OnClick()

		this.BackFromAdvancedSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void BackFromAdvancedSettings()
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		ulong local3 = 0

		System.String string = _ServerGameSettings.ToJsonString(local3, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit
		ulong local7 = 0

		System.String string2 = _ServerGameSettings_Edit.ToJsonString(local7, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		System.Boolean boolean = string.Equals(string2) //(String value)

		if (boolean != False)
		    System.Int32 3 = 3

		    this.SwitchView(3) //(ViewState state)
		    return
		endif
        
		UnityEngine.RectTransform unsavedChangesPopupNode = this.UnsavedChangesPopupNode

		StunShared.UI.UIHelper.SetActive(unsavedChangesPopupNode, True) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OpenUnsavedChangesPopup()
		UnityEngine.RectTransform unsavedChangesPopupNode = this.UnsavedChangesPopupNode

		StunShared.UI.UIHelper.SetActive(unsavedChangesPopupNode, True) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean SettingsHasChanges()
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		ulong local3 = 0

		System.String string = _ServerGameSettings.ToJsonString(local3, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)
		ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit
		ulong local7 = 0

		System.String string2 = _ServerGameSettings_Edit.ToJsonString(local7, True) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		System.Boolean boolean = string.Equals(string2) //(String value)
		System.Boolean local11 = boolean == False
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_CancelSavePreset()

		System.Boolean boolean = this.TryCloseActivePopup()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_SavePreset()
		ulong local1 = 0
		TMPro.TMP_InputField presetNameInputField = this.PresetNameInputField
		System.String m_Text = presetNameInputField.m_Text

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		if (isNullOrWhiteSpace == False)
		    TMPro.TMP_InputField presetDescriptionInputField = this.PresetDescriptionInputField
		    System.String m_Text2 = presetDescriptionInputField.m_Text
		    ProjectM.ServerGameSettings _ServerGameSettings_Edit = this._ServerGameSettings_Edit
		    ProjectM.ServerGameSettingsTemplate serverGameSettingsTemplate = new ProjectM.ServerGameSettingsTemplate()

		    serverGameSettingsTemplate..ctor(m_Text, m_Text2, _ServerGameSettings_Edit) //(String name, String description, ServerGameSettings settings)

		    System.String userPresetsPath = this.UserPresetsPath

		    System.Guid guid = System.Guid.NewGuid()

		    System.String string = .ToString()

		    System.String string2 = System.IO.Path.Combine(userPresetsPath, string) //(String path1, String path2)
		    ulong local20 = 0

		    serverGameSettingsTemplate.SaveToPath(string2, True, local20) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)

		    System.Boolean boolean = this.TryCloseActivePopup()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_CancelLoadPreset()

		System.Boolean boolean = this.TryCloseActivePopup()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_LoadPreset()
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedPresetEntry, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry2 = this._SelectedPresetEntry
		    ProjectM.ServerGameSettings _Settings = _SelectedPresetEntry2._Settings
		    this._ServerGameSettings = _Settings

		    System.Boolean boolean2 = this.TryCloseActivePopup()
		    ProjectM.UI.PlayHostMenuView/ViewState _CurrentViewState = this._CurrentViewState

		    this.SwitchView(_CurrentViewState) //(ViewState state)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_CancelDeletePreset()
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode
		ulong local3 = 0

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode, local3) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void CloseDeletePresetSubPopup()
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode
		ulong local3 = 0

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode, local3) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_DeletePreset()

		System.Boolean boolean = this.TryDeletePreset()

		if (boolean != False)
		    UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode
		    ulong local5 = 0

		    StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode, local5) //(RectTransform transform, Boolean isActive)

		    this.RefreshPresetList()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryDeletePreset()
		ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry = this._SelectedPresetEntry
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SelectedPresetEntry, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.SavedServerSettingsPresetEntry _SelectedPresetEntry2 = this._SelectedPresetEntry
		    System.String _FullFilePath = _SelectedPresetEntry2._FullFilePath

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_FullFilePath) //(String value)

		    if (isNullOrEmpty == False)

		        System.Boolean boolean2 = _FullFilePath.EndsWith(".json") //(String value)

		        if (boolean2 != False)

		            System.IO.File.Delete(_FullFilePath) //(String path)
		            return True

		            System.String string = System.String.Concat("Error trying to delete Preset File: ", _FullFilePath) //(String str0, String str1)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            UnityEngine.Debug.LogException()
		        endif
                
		        ulong local17 = 0
		        return local17
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_UnsavedChanges_No()

		System.Boolean boolean = this.TryCloseActivePopup()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void OnButtonClick_UnsavedChanges_Yes()

		System.Boolean boolean = this.TryCloseActivePopup()
		System.Int32 3 = 3

		this.SwitchView(3) //(ViewState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void Update()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.PlayHostMenuView/HostMode _HostMode = this._HostMode

		if (_HostMode == 0)
		    LocalizedText viewHeaderText = this.ViewHeaderText
		    StunLocalization.LocalizationKey lK_TitleSoloCoop = this.LK_TitleSoloCoop

		    viewHeaderText.Set(lK_TitleSoloCoop) //(LocalizationKey localizationKey)

		    if (viewHeaderText != 0)
                goto INSN_180842BED
            endif
		    StunShared.UI.UI_Cache`1<ProjectM.UI.SaveListEntryComponent> _SaveEntries = this._SaveEntries

		    _SaveEntries.StartUpdate()
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _ServerSaves = this._ServerSaves

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_180842B3E
            endif
		    StunShared.UI.UI_Cache`1<ProjectM.UI.SaveListEntryComponent> _SaveEntries2 = this._SaveEntries
		    ulong local15 = 0

		    System.Boolean element = _SaveEntries2.GetElement(local3, local15) //(T& element, Int32 index)
		    System.Int32 _Selected = this._Selected
		    System.Boolean local18 = _Selected == 
		      = local2.
		      = _Selected.

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace()
		      = local2.

		    if (isNullOrWhiteSpace != False)
                goto INSN_180842AC4
            endif
		      = isNullOrWhiteSpace.
		else

		    if (_HostMode == 1)
		        LocalizedText viewHeaderText2 = this.ViewHeaderText

		        INSN_180842AC4:
		    endif
            
		      = _HostMode.
		    System.Action`2<System.Boolean,System.Int32> action = new System.Action`2<System.Boolean,System.Int32>()

		    action..ctor(this, {'<Update>b__205_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    local3.SetData()

		    INSN_180842B3E:

		    .Dispose()

		    if (local25 != 0)
                goto INSN_180842C37
            endif

		    .EndUpdate()

		    .set_interactable()

		    UnityEngine.GameObject gameObject = .gameObject
		    System.Boolean local29 = "{il2cpp field on {'constant44' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x18}" <= 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local29) //(GameObject gameObject, Boolean isActive)

		    INSN_180842BED:
		    return
		    throw new System.NullReferenceException()

		    INSN_180842C37:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown()

		if (isInputDown != False)

		    System.Boolean boolean = this.TryCloseActivePopup()

		    if (boolean == False)
		        ProjectM.UI.PlayHostMenuView/ViewState _CurrentViewState = this._CurrentViewState

		        if (boolean != False)

		            if (boolean != False)

		                if (_CurrentViewState == 1)

		                    this.BackFromAdvancedSettings()
		                    return
		                endif
                        
		                System.Int32 17 = 17

		                ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean TryCloseActivePopup()
		UnityEngine.RectTransform savePresetPopupNode = this.SavePresetPopupNode

		UnityEngine.GameObject gameObject = savePresetPopupNode.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != False)
		    UnityEngine.RectTransform savePresetPopupNode2 = this.SavePresetPopupNode
		    ulong local9 = 0

		    StunShared.UI.UIHelper.SetActive(savePresetPopupNode2, local9) //(RectTransform transform, Boolean isActive)
		endif
        
		UnityEngine.RectTransform loadPresetPopupNode = this.LoadPresetPopupNode

		UnityEngine.GameObject gameObject2 = loadPresetPopupNode.gameObject

		System.Boolean activeSelf2 = gameObject2.activeSelf

		if (activeSelf2 == False)
            goto INSN_180841807
        endif
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode

		UnityEngine.GameObject gameObject3 = deletePresetSubPopupNode.gameObject

		System.Boolean activeSelf3 = gameObject3.activeSelf

		if (activeSelf3 != False)
            goto INSN_1808417F3
        endif

		INSN_1808417F3:
		UnityEngine.RectTransform deletePresetSubPopupNode2 = this.DeletePresetSubPopupNode
		ulong local23 = 0

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode2, local23) //(RectTransform transform, Boolean isActive)

		INSN_180841807:
		UnityEngine.RectTransform unsavedChangesPopupNode = this.UnsavedChangesPopupNode

		UnityEngine.GameObject gameObject4 = unsavedChangesPopupNode.gameObject

		System.Boolean activeSelf4 = gameObject4.activeSelf

		if (activeSelf4 == False)
            goto INSN_180841841
        endif
		UnityEngine.RectTransform unsavedChangesPopupNode2 = this.UnsavedChangesPopupNode
		ulong local31 = 0

		StunShared.UI.UIHelper.SetActive(unsavedChangesPopupNode2, local31) //(RectTransform transform, Boolean isActive)

		INSN_180841841:
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean PopupHandleBack_LoadPreset()
		UnityEngine.RectTransform deletePresetSubPopupNode = this.DeletePresetSubPopupNode

		UnityEngine.GameObject gameObject = deletePresetSubPopupNode.gameObject

		System.Boolean activeSelf = gameObject.activeSelf
		ulong local7 = 0

		if (activeSelf == False)
		    UnityEngine.RectTransform loadPresetPopupNode = this.LoadPresetPopupNode

		    StunShared.UI.UIHelper.SetActive(loadPresetPopupNode, local7) //(RectTransform transform, Boolean isActive)
		    return True
		endif
        
		UnityEngine.RectTransform deletePresetSubPopupNode2 = this.DeletePresetSubPopupNode

		StunShared.UI.UIHelper.SetActive(deletePresetSubPopupNode2, local7) //(RectTransform transform, Boolean isActive)
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Boolean IsValidFilename(System.String fileName)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(fileName) //(String value)
		System.Boolean local4 = isNullOrWhiteSpace == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void .ctor()
		System.Single[] local1 = new System.Single[4]

		local1 = new System.Single[] {1142292480, 1149698048, 1158086656, 1163984896}
		this._DayLengths = local1
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor("^[a-zA-Z0-9\s-]*$") //(String pattern)
		this._SaveNameRegex = regex
		System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry> list = new System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry>()

		list..ctor()
		this._PresetEntries = list
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> list2 = new System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>()

		list2..ctor()
		this.VBloodUnitFields = list2
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> list3 = new System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>()

		list3..ctor()
		this.JournalFields = list3

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Awake>b__102_0()
		System.Int32 3 = 3

		this.SwitchView(3) //(ViewState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Awake>b__102_1()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		System.String serverInstuctionsURL = general.ServerInstuctionsURL

		this.OpenURL(serverInstuctionsURL) //(String url)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Awake>b__102_2()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		System.String serverPartnerURL = general.ServerPartnerURL

		this.OpenURL(serverPartnerURL) //(String url)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Awake>b__102_3()

		if (constant1 == 0)
		endif
        
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		_ServerGameSettings.GameModeType = 0
		ulong local3 = 0

		this.InitGameSettings(local3) //(GameModeSelectionFlow gameMode)
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider = this.ClanSizeSlider
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clanSizeSlider, local6) //(Object x, Object y)

		if (boolean == True)
            goto INSN_180842496
        endif
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider2 = this.ClanSizeSlider
		ProjectM.ServerGameSettings _ServerGameSettings2 = this._ServerGameSettings
		_ServerGameSettings2.ClanSize = clanSizeSlider2

		INSN_180842496:
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvE = this.GameModeSelectButton_PvE

		gameModeSelectButton_PvE.ForceHilight = True
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvP = this.GameModeSelectButton_PvP
		ulong local14 = 0

		gameModeSelectButton_PvP.ForceHilight = local14

		this.CheckGameSettingsPresetMatch()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Awake>b__102_4()

		if (constant1 == 0)
		endif
        
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		_ServerGameSettings.GameModeType = 1

		this.InitGameSettings(1) //(GameModeSelectionFlow gameMode)
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider = this.ClanSizeSlider
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clanSizeSlider, local5) //(Object x, Object y)

		if (boolean == True)
            goto INSN_180842586
        endif
		ProjectM.UI.CustomGameSettings_Slider clanSizeSlider2 = this.ClanSizeSlider
		ProjectM.ServerGameSettings _ServerGameSettings2 = this._ServerGameSettings
		_ServerGameSettings2.ClanSize = clanSizeSlider2

		INSN_180842586:
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvE = this.GameModeSelectButton_PvE
		ulong local11 = 0

		gameModeSelectButton_PvE.ForceHilight = local11
		ProjectM.UI.SimpleStunButton gameModeSelectButton_PvP = this.GameModeSelectButton_PvP

		gameModeSelectButton_PvP.ForceHilight = True

		this.CheckGameSettingsPresetMatch()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Init_HostNewServer>b__109_0(System.Single v)

		this.CheckStartNewButton()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Init_HostNewServer>b__109_1(System.Boolean x)
		ProjectM.UI.CustomGameSettings_Slider maxUsersSlider = this.MaxUsersSlider

		if (x == False)

		    StunShared.UI.UIHelper.SetActive(maxUsersSlider, True) //(MonoBehaviour behaviour, Boolean isActive)
		    ProjectM.UI.CustomGameSettings_Slider maxUsersSlider2 = this.MaxUsersSlider

		    maxUsersSlider2.SetValue(4) //(Single newValue)
		    return
		endif
        
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(maxUsersSlider, local6) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.CustomGameSettings_Slider maxUsersSlider3 = this.MaxUsersSlider

		maxUsersSlider3.SetValue(1) //(Single newValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Init_HostNewServer>b__109_2(System.Single v)
		ProjectM.ServerGameSettings _ServerGameSettings = this._ServerGameSettings
		_ServerGameSettings.ClanSize = 

		this.CheckGameSettingsPresetMatch()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView
	System.Void <Update>b__205_0(System.Boolean selected, System.Int32 index)
		this._Selected = 0xFFFFFFFF
		return
		throw new System.NullReferenceException()


