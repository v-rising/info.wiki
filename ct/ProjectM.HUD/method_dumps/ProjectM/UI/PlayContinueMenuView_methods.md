Type: PlayContinueMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Single get_DiscoveyTime()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		return realtimeSinceStartup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void Awake()
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		System.Int32 64 = 64

		passwordInputField.characterLimit = 64
		ProjectM.ServerInfoContainer serverInfoContainer2 = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField2 = serverInfoContainer2.PasswordInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = passwordInputField2.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(this, {'<Awake>b__34_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction) //(UnityAction`1 call)
		ProjectM.ServerInfoContainer serverInfoContainer3 = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField3 = serverInfoContainer3.PasswordInputField
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = passwordInputField3.m_OnSubmit
		UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction2..ctor(this, {'<Awake>b__34_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnSubmit.AddListener(unityAction2) //(UnityAction`1 call)
		ProjectM.ServerInfoContainer serverInfoContainer4 = this.ServerInfoContainer
		TMPro.TMP_InputField playersInputField = serverInfoContainer4.PlayersInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = playersInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction3 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction3..ctor(this, {'<Awake>b__34_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction3) //(UnityAction`1 call)
		ProjectM.ServerInfoContainer serverInfoContainer5 = this.ServerInfoContainer
		ProjectM.UI.SimpleStunButton moreDetailsButton = serverInfoContainer5.MoreDetailsButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = moreDetailsButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<Awake>b__34_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction4) //(UnityAction call)
		NewServerListEntryComponent serverListEntryPrefab = this.ServerListEntryPrefab
		UnityEngine.RectTransform serverListEntriesParent = this.ServerListEntriesParent
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> uI_Cache = new StunShared.UI.UI_Cache`1<NewServerListEntryComponent>()
		ulong local25 = 0
		System.Int32 -1 = 4294967295

		uI_Cache..ctor(serverListEntryPrefab, serverListEntriesParent, -1, local25) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		this._ServerListEntries = uI_Cache
		NewSaveListEntryComponent saveListEntryPrefab = this.SaveListEntryPrefab
		UnityEngine.RectTransform saveListEntriesParent = this.SaveListEntriesParent
		StunShared.UI.UI_Cache`1<NewSaveListEntryComponent> uI_Cache2 = new StunShared.UI.UI_Cache`1<NewSaveListEntryComponent>()
		System.Int32 -1 = 4294967295

		uI_Cache2..ctor(saveListEntryPrefab, saveListEntriesParent, -1, local25) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		this._SaveListEntries = uI_Cache2
		ProjectM.UI.SimpleStunButton mainStateBackButton = this.MainStateBackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = mainStateBackButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'OnButtonClick_Back' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton joinButton = this.JoinButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = joinButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'OnButtonClick_Join' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostButton = this.HostButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = hostButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'OnButtonClick_Host' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.SimpleStunButton refreshButton = this.RefreshButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = refreshButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'<Awake>b__34_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction8) //(UnityAction call)
		ProjectM.Network.DiscoveryClient discoveryClient = new ProjectM.Network.DiscoveryClient()

		discoveryClient..ctor()
		this._DiscoveryClient = discoveryClient
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> list = new System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>()

		list..ctor()
		this._ConnectCheckServers = list
		NewServerListEntryComponent serverListEntryPrefab2 = this.ServerListEntryPrefab
		StunScrollRect scrollRectTest = this.ScrollRectTest

		UnityEngine.Transform transform = serverListEntryPrefab2.transform

		if (transform != 0)
		endif
        
		System.Int32 2 = 2

		scrollRectTest.Initialize(local25, 2) //(RectTransform prefab, Int32 stepsPerEntry)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OpenPopup(ProjectM.UI.SimplePopupBase popup)
		ProjectM.UI.SimplePopupBase _ActivePopup = this._ActivePopup
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ActivePopup, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimplePopupBase _ActivePopup2 = this._ActivePopup

		    _ActivePopup2.Close()
		endif
        

		ProjectM.UI.SimplePopupBase simplePopupBase = popup.Show()
		this._ActivePopup = simplePopupBase
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void Start()
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Auth.SteamPlatformSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		System.Boolean boolean = existingSystem.TryGetPlatformId(local2) //(UInt64& platformId)

		if (boolean == False)
		    ProjectM.Shared.ServerHistory serverHistory = new ProjectM.Shared.ServerHistory()

		    serverHistory..ctor()
		    this._ServerHistory = serverHistory
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries = serverHistory.Entries
		    System.Comparison`1<ProjectM.Shared.ServerHistoryEntry> <>9__36_0 = ProjectM.UI.PlayContinueMenuView/<>c.<>9__36_0

		    if (<>9__36_0 == 0)
		        ProjectM.UI.PlayContinueMenuView/<>c <>c = ProjectM.UI.PlayContinueMenuView/<>c.<>9
		        System.Comparison`1<ProjectM.Shared.ServerHistoryEntry> comparison = new System.Comparison`1<ProjectM.Shared.ServerHistoryEntry>()

		        comparison..ctor(<>c, {'<Start>b__36_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.UI.PlayContinueMenuView/<>c.<>9 = comparison
		    endif
            

		    entries.Sort(<>9__36_0) //(Comparison`1 comparison)
		    ulong local14 = 0

		    ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		    this._InputSystem = inputSystem
		    ProjectM.InputSystem _InputSystem = this._InputSystem
		    ulong local17 = 0

		    _InputSystem.AddInputContext<ProjectM.UI.PlayContinueMenuView>(this, local17) //(TContext inputContext, Int32 order)
		    ulong local18 = 0

		    System.Collections.Generic.List`1<ProjectM.SaveFileData> serversWithSaves = ProjectM.ServerRuntimeSettings.GetServersWithSaves()
		    this._Saves = serversWithSaves
		    T[] _items = serversWithSaves._items
		    System.Int32 length = _items.Length
		      = <>9__36_0.
		    ulong local22 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = <>9__36_0.
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves

		    if (local2 >= )
                goto INSN_181E10E4A
            endif
		      = length.
		      = <>9__36_0.

		    System.Boolean boolean2 = _Saves.Equals(local2) //(String value)

		    if (boolean2 != False)
                goto INSN_181E10E22
            endif
		    local2 += 1
		endif
        

		System.Boolean boolean3 = ProjectM.Shared.ServerHistory.TryGetServerHistory()

		if (boolean3 != False)
		    ulong local28 = 0

		    ProjectM.UI.ServerListSystem system = ProjectM.UI.ServerListSystem.GetSystem()
		    System.Int64 local30 = 32
		      = local28.
		      = local28.
		    ulong local31 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local28.
		    System.Int32 32 = 32

		    System.Boolean isIPv4 = .IsIPv4

		    if (isIPv4 == False)
                goto INSN_181E10E04
            endif
		      = local28.
		      = local28.

		    System.String string = .ToString()
		    ulong local36 = 0

		    System.Boolean boolean4 = Stunlock.Network.IPUtility.TryParseStringToIp(string, local2) //(String IP, UInt32& ip)

		    if (boolean4 == False)
                goto INSN_181E10E04
            endif
		      = local28.
		    System.Int64 local38 = 1

		    system.PingServer(local2, local36, local38) //(UInt32 ip, UInt16 port, Boolean force)

		    INSN_181E10E04:
		    local2 += 1
		    local30 += 8

		    INSN_181E10E22:
		      = boolean4.

		    system.RemoveAt(local30) //(Int32 index)

		    INSN_181E10E4A:
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves2 = this._Saves
		    System.Comparison`1<ProjectM.SaveFileData> <>9__36_1 = ProjectM.UI.PlayContinueMenuView/<>c.<>9__36_1

		    if (<>9__36_1 != 0)
                goto INSN_181E10F00
            endif
		    ProjectM.UI.PlayContinueMenuView/<>c <>c2 = ProjectM.UI.PlayContinueMenuView/<>c.<>9
		    System.Comparison`1<ProjectM.SaveFileData> comparison2 = new System.Comparison`1<ProjectM.SaveFileData>()

		    comparison2..ctor(<>c2, {'<Start>b__36_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.UI.PlayContinueMenuView/<>c.<>9 = comparison2

		    INSN_181E10F00:

		    _Saves2.Sort(comparison2) //(Comparison`1 comparison)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnButtonClick_Back()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnButtonClick_Join()

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (constant11 != 0)
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _ConnectCheckServers = this._ConnectCheckServers

		        _ConnectCheckServers.Clear()

		        ProjectM.Network.ServerInfo value2 = _ConnectCheckServers.Value
		          = value2.
		          = value2.
		          = value2.
		          = value2.
		          = value2.
		          = value2.
		          = value2.
		          = value2.

		        ProjectM.Network.ServerInfo value3 = _ConnectCheckServers.Value
		          = value3.
		          = value3.
		          = value3.
		          = value3.
		          = value3.
		          = value3.
		          = value3.
		          = value3.

		        System.Boolean boolean = ProjectM.Network.ServerInfo.TryCreate()

		        if (boolean != False)

		            ProjectM.Network.ServerInfo value4 = _ConnectCheckServers.Value
		              = value4.
		              = value4.
		              = value4.
		              = value4.
		              = value4.
		              = value4.
		              = value4.
		              = value4.

		            if (value4 != 0)
		                ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		                TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		            endif
                    

		            ProjectM.Network.ServerInfo value5 = _ConnectCheckServers.Value
		              = value5.
		              = value5.
		              = value5.
		              = value5.
		              = value5.
		              = value5.
		              = value5.
		              = value5.

		            ProjectM.Network.ServerInfo value6 = _ConnectCheckServers.Value
		              = value6.
		              = value6.
		              = value6.
		              = value6.
		              = value6.
		              = value6.
		              = value6.
		              = value6.

		            Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		              = connectAddress.

		            ..ctor("") //(String source)

		            ProjectM.UI.GameHelper.LaunchGame()
		        endif
                
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnButtonClick_Host()
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		System.Int32 _SelectedSaveIndex = this._SelectedSaveIndex
		System.Int32 _size = _Saves._size

		if (_SelectedSaveIndex < _size)
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Saves._items
		    T t = _items[_SelectedSaveIndex]
		      = .

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace()

		    if (isNullOrWhiteSpace != False)
                goto INSN_181E0FBA2
            endif

		    System.String string = _Saves.Trim()
		    System.Int64 local11 = 32

		    System.String string2 = string.Replace(local11, null) //(Char oldChar, Char newChar)

		    System.String string3 = string2.Replace("  ", " ") //(String oldValue, String newValue)
		      = .

		    UnityEngine.PlayerPrefs.SetString("LastServerSaveName", "  ") //(String key, String value)
		      = .

		    UnityEngine.PlayerPrefs.SetInt()

		    System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(string3) //(String saveName)
		      = .

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.

		    ..ctor()
		      = .
		      = connectAddress.

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		      = fixedString512.

		    if (connectAddress == 0)

		        Unity.Collections.FixedString512 fixedString5122 = Unity.Collections.FixedString512.op_Implicit()
		          = fixedString5122.

		        if (connectAddress != 0)
                    goto INSN_181E0FB00
                endif

		        ProjectM.UI.GameHelper.LaunchGame()
		    endif
            
		    return

		    INSN_181E0FBA2:

		    UnityEngine.Debug.LogError("We need a Save Name!") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.SimplePopupBase _ActivePopup = this._ActivePopup
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ActivePopup, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimplePopupBase _ActivePopup2 = this._ActivePopup

		    System.Boolean isOpen = _ActivePopup2.IsOpen

		    if (isOpen != False)
		        ProjectM.UI.SimplePopupBase _ActivePopup3 = this._ActivePopup
		        ProjectM.InputFlag inputsDown = inputState.InputsDown
		        ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		        ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		        System.Single single = inputState.MouseWorldPosition.z
		        Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		        System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		          = inputState.
		          = inputState.

		        _ActivePopup3.HandleInput()
		    else

		        System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		        if (isInputDown != False)
		            System.Int32 2 = 2

		            ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void GoBack()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void Update()
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 enumeratorInstance = new ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		this.UpdateConnectDiscovery()
		ulong local9 = 0

		ProjectM.UI.ServerListSystem system = ProjectM.UI.ServerListSystem.GetSystem()
		enumeratorInstance.serverListSystem = system
		ProjectM.UI.ServerListSystem serverListSystem = enumeratorInstance.serverListSystem
		ulong local12 = 0
		System.Int32 1 = 1

		serverListSystem.GetFilteredServerListEntries()
		ulong local15 = 0
		this._SelectedSaveEntry = local15
		this._SelectedSaveEntry.has_value = local15
		this. = local15
		this. = local15
		this. = local15
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries = this._CachedContinueServerListEntries

		_CachedContinueServerListEntries.Clear()
		ProjectM.Shared.ServerHistory _ServerHistory = this._ServerHistory
		System.Int64 local18 = 32
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries = _ServerHistory.Entries

		if (local2 < )
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries2 = _ServerHistory.Entries
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entries2._items

		    if ( == 0)
		        ulong local23 = 0
		        ulong local24 = 0
		        System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedServerListEntries = this._CachedServerListEntries

		        if (local24 < )
		              = local2.
		            T local27 = _items[2]
		            T local28 = _items[0]
		            T local29 = _items[2]
		            T local30 = _items[4]
		            T local31 = _items[6]
		            T local32 = _items[8]
		            T local33 = _items[10]
		            T local34 = _items[12]

		            [instruction error - managed method being called is null]

		            if (_items != 0)
		                System.String _SelectedSession = this._SelectedSession

		                [instruction error - managed method being called is null]

		                if (_items != 0)
		                    ulong local38 = 0

		                    _SelectedSession..ctor(local38) //(T value)
		                    this._SelectedServerEntry = constant63
		                    T local41 = _items[0]
		                    this._SelectedServerEntry = 
		                    T local42 = _items[2]
		                    this._SelectedServerEntry = local41
		                    T local43 = _items[4]
		                    this._SelectedServerEntry = local42
		                    T local44 = _items[6]
		                    this._SelectedServerEntry = local43
		                    T local45 = _items[8]
		                    this._SelectedServerEntry = local44
		                    T local46 = _items[10]
		                    this._SelectedServerEntry = local45
		                    T local47 = _items[12]
		                    this._SelectedServerEntry = local46
		                    T local48 = _items[14]
		                    this._SelectedServerEntry = local47
		                    this._SelectedServerEntry = local48
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries2 = this._CachedContinueServerListEntries

		                _CachedContinueServerListEntries2.Add()
		            endif
                    
		            local24 += 1
		        endif
                

		        if (local23 != 0)
                    goto INSN_181E12906
                endif
		          = local2.
		          = local2.
		        System.Int32 32 = 32

		        System.Boolean isIPv4 = .IsIPv4
		        System.Int32 32 = 32

		        System.Boolean isIPv42 = .IsIPv4

		        if (isIPv42 == False)
                    goto INSN_181E1272D
                endif
		          = local2.
		          = local2.

		        System.String string = .ToString()
		          = local2.

		        INSN_181E1272D:
		          = local2.
		        System.String _SelectedSession2 = this._SelectedSession

		        [instruction error - managed method being called is null]

		        if (string == 0)
                    goto INSN_181E12870
                endif
		        ulong local60 = 0

		        _SelectedSession2..ctor(local60) //(T value)
		        ulong local62 = 0
		        System.Int32 m_stringLength = string.m_stringLength
		        this._SelectedServerEntry = constant73
		          = string.
		        this._SelectedServerEntry = m_stringLength
		          = string.
		        this._SelectedServerEntry = constant73
		          = string.
		        this._SelectedServerEntry = m_stringLength
		          = string.
		        this._SelectedServerEntry = constant73
		          = string.
		        this._SelectedServerEntry = m_stringLength
		          = string.
		        this._SelectedServerEntry = constant73
		          = string.
		        this._SelectedServerEntry = m_stringLength
		          = string.
		        this._SelectedServerEntry = constant73
		        this._SelectedServerEntry = m_stringLength

		        INSN_181E12870:
		        System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries3 = this._CachedContinueServerListEntries

		        _CachedContinueServerListEntries3.Add(local62) //(T item)
		    endif
            
		    ProjectM.Shared.ServerHistory _ServerHistory2 = this._ServerHistory
		    local2 += 1
		    local18 += 8
		endif
        
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries4 = this._CachedContinueServerListEntries
		System.Comparison`1<ProjectM.UI.ServerListEntryUIData> <>9__44_0 = ProjectM.UI.PlayContinueMenuView/<>c.<>9__44_0

		if (<>9__44_0 != 0)
            goto INSN_181E129D0
        endif
		ProjectM.UI.PlayContinueMenuView/<>c <>c = ProjectM.UI.PlayContinueMenuView/<>c.<>9
		System.Comparison`1<ProjectM.UI.ServerListEntryUIData> comparison = new System.Comparison`1<ProjectM.UI.ServerListEntryUIData>()

		comparison..ctor(<>c, {'<Update>b__44_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UI.PlayContinueMenuView/<>c.<>9 = comparison

		INSN_181E129D0:

		_CachedContinueServerListEntries4.Sort(comparison) //(Comparison`1 comparison)
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries5 = this._CachedContinueServerListEntries
		StunScrollRect scrollRectTest = this.ScrollRectTest

		scrollRectTest.Refresh()
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries = this._ServerListEntries

		_ServerListEntries.StartUpdate()
		System.Int64 local75 = _CachedContinueServerListEntries4 * 152
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries6 = this._CachedContinueServerListEntries

		if (_CachedContinueServerListEntries4 >= )
            goto INSN_181E12D67
        endif
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_1 enumeratorInstance2 = new ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_1()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance2
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries7 = this._CachedContinueServerListEntries
		ulong local80 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = _CachedContinueServerListEntries7._items
		T t = _items2[local75]
		enumeratorInstance2.data = t
		enumeratorInstance2. = 
		enumeratorInstance2. = t
		enumeratorInstance2. = 
		enumeratorInstance2. = t
		enumeratorInstance2. = 
		enumeratorInstance2. = t
		enumeratorInstance2. = 
		enumeratorInstance2. = t

		if ( == 0)
            goto INSN_181E12BB8
        endif
		  = enumeratorInstance2.
		ulong local84 = 0

		System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp(local80, local2) //(String IP, UInt32& ip)

		if (boolean == False)
            goto INSN_181E12BB8
        endif
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals1 = enumeratorInstance2.CS$<>8__locals1
		ProjectM.UI.ServerListSystem serverListSystem2 = cS$<>8__locals1.serverListSystem
		  = enumeratorInstance2.
		ulong local88 = 0

		serverListSystem2.PingServer(local2, local84, local88) //(UInt32 ip, UInt16 port, Boolean force)

		INSN_181E12BB8:
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries2 = this._ServerListEntries
		ulong local91 = 0

		System.Boolean element = _ServerListEntries2.GetElement(local2, local91) //(T& element, Int32 index)

		if (element == False)
            goto INSN_181E12C91
        endif
		System.Action`1<NewServerListEntryComponent> action = new System.Action`1<NewServerListEntryComponent>()

		action..ctor(enumeratorInstance2, {'<Update>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals12 = enumeratorInstance2.CS$<>8__locals1
		System.Action`1<NewServerListEntryComponent> <>9__2 = cS$<>8__locals12.<>9__2

		if (<>9__2 != 0)
            goto INSN_181E12C6C
        endif
		System.Action`1<NewServerListEntryComponent> action2 = new System.Action`1<NewServerListEntryComponent>()

		action2..ctor(cS$<>8__locals12, {'<Update>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		cS$<>8__locals12.<>9__2 = action2

		INSN_181E12C6C:
		ulong local97 = 0

		local2.Initialize(action, action2, local97) //(Action`1 onClick, Action`1 onDoubleClick, Action`1 onDeleteClicked)

		INSN_181E12C91:
		  = enumeratorInstance2.
		System.String _SelectedSession3 = this._SelectedSession

		[instruction error - managed method being called is null]
		ProjectM.UI.ServerListEntryUIData data = enumeratorInstance2.data
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.

		local2.RefreshData()
		local2. = _CachedContinueServerListEntries4
		local75 += 152
		_CachedContinueServerListEntries4 += 1

		INSN_181E12D67:
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries3 = this._ServerListEntries

		_ServerListEntries3.EndUpdate()
		StunShared.UI.UI_Cache`1<NewSaveListEntryComponent> _SaveListEntries = this._SaveListEntries

		_SaveListEntries.StartUpdate()
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		ulong local106 = 0
		ulong local107 = 0
		System.Int32 32 = 32

		if (local106 < )
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_2 enumeratorInstance3 = new ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_2()

		    enumeratorInstance3..ctor()
		    enumeratorInstance3.CS$<>8__locals2 = enumeratorInstance3
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves2 = this._Saves
		    ulong local111 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    ulong local113 = 0
		      = _Saves2.
		      = local113.
		      = _Saves2.
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals2 = enumeratorInstance3.CS$<>8__locals2
		      = _Saves2.
		    StunShared.UI.UI_Cache`1<NewSaveListEntryComponent> _SaveListEntries2 = this._SaveListEntries

		    System.Boolean element2 = _SaveListEntries2.GetElement()

		    if (element2 != False)
		        enumeratorInstance3.index = local107
		        System.Action action3 = new System.Action()

		        action3..ctor(enumeratorInstance3, {'<Update>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals22 = enumeratorInstance3.CS$<>8__locals2
		        System.Action <>9__4 = cS$<>8__locals22.<>9__4

		        if (<>9__4 == 0)
		            System.Action action4 = new System.Action()

		            action4..ctor(cS$<>8__locals22, {'<Update>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            cS$<>8__locals22.<>9__4 = action4
		        endif
                

		        .Initialize(action3, <>9__4) //(Action onClick, Action onDoubleClick)
		    endif
            
		    System.Int32 _SelectedSaveIndex = this._SelectedSaveIndex
		    System.Boolean local126 = _SelectedSaveIndex == local107

		    _SaveListEntries2.RefreshData()

		    if (_SelectedSaveIndex != local107)
                goto INSN_181E12FF4
            endif

		    _SaveListEntries2..ctor()
		    this._SelectedSaveEntry = data
		    this. = 

		    INSN_181E12FF4:
		    System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves3 = this._Saves
		    local107 += 1
		     += 8
		    local106 = local107

		    if (_Saves3 == 0)
		    endwhile
            
		    goto INSN_181E13015
            
		else
		    StunShared.UI.UI_Cache`1<NewSaveListEntryComponent> _SaveListEntries3 = this._SaveListEntries

		    _SaveListEntries3.EndUpdate()

		    this.UpdateServerInfoView()
		    ProjectM.UI.SimpleStunButton hostButton = this.HostButton
		    ulong local134 = 0

		    UnityEngine.Transform transform = hostButton.transform
		      = this.

		    StunShared.UI.UIHelper.SetActive(transform, local134) //(Transform transform, Boolean isActive)
		    ProjectM.UI.SimpleStunButton joinButton = this.JoinButton

		    UnityEngine.Transform transform2 = joinButton.transform
		    System.Boolean local140 =  == 0

		    StunShared.UI.UIHelper.SetActive(transform2, local140) //(Transform transform, Boolean isActive)
		    ProjectM.UI.SimpleStunButton joinButton2 = this.JoinButton

		    if ( != 0)

		        T value = transform2.Value

		        if ( == 0)

		            T value2 = transform2.Value
		              = .

		            if (value2 == 0)
		            else
		                ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		                TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		                System.String m_Text = passwordInputField.m_Text

		                [instruction error - managed method being called is null]
		                System.Boolean local151 = serverInfoContainer == 0
		            else
		                ulong local152 = 0
		            endif
                    

		            joinButton2.interactable = local152
		            System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves4 = this._Saves
		            UnityEngine.RectTransform saveListRoot = this.SaveListRoot
		            System.Boolean local156 =  > 0

		            StunShared.UI.UIHelper.SetActive(saveListRoot, local156) //(RectTransform transform, Boolean isActive)
		            System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedContinueServerListEntries8 = this._CachedContinueServerListEntries
		            UnityEngine.RectTransform serverListRoot = this.ServerListRoot
		            System.Boolean local160 =  > 0

		            StunShared.UI.UIHelper.SetActive(serverListRoot, local160) //(RectTransform transform, Boolean isActive)
		            ProjectM.UI.Popup_ServerSettingDetails serverSettingsPopup = this.ServerSettingsPopup
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void UpdateServerInfoView()
		ulong local2 = 0
		System.Int32 80 = 80
		System.Int32 88 = 88

		if ( != local2)

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (value != 0)

		        ProjectM.Auth.ServerListExtendedData value2 = .Value
		        System.Int32 local7 = value2.DaysRunning

		        ..ctor(local7) //(T value)
		    endif
            
		    ulong local8 = 0
		    ulong local10 = 0
		    System.Text.StringBuilder _DescriptionSB = this._DescriptionSB

		    System.String string = _DescriptionSB.ToString()

		    ..ctor(string) //(T value)

		    ..ctor(string) //(T value)

		    System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(string) //(IEnumerable`1 source)
		    System.Boolean local14 = isNullOrEmpty == False

		    ..ctor()
		    System.String _Password = this._Password
		    System.Nullable`1<ProjectM.CastleHeartDamageMode> _CastleHeartDamageMode = this._CastleHeartDamageMode
		    System.Nullable`1<System.Boolean> _BloodBoundEnabled = this._BloodBoundEnabled
		    System.Boolean _SetPasswordFocus = this._SetPasswordFocus

		    ..ctor(_Password) //(T value)
		endif
        

		if ( == local2)
            goto INSN_181E11ED2
        endif

		T value3 = .Value
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		  = .
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _Saves._items
		ulong local23 = 0
		ulong local24 = 0
		T t = _items[]
		  = .
		  = .
		T local29 = _items[4]

		..ctor(local29) //(T value)
		  = .
		  = .
		  = .
		ulong local31 = 0

		System.Boolean isHardCore = .IsHardCore()
		  = .
		  = isHardCore.

		..ctor(local31) //(T value)
		  = .
		  = isHardCore.

		..ctor(local31) //(T value)

		..ctor(local31) //(T value)

		INSN_181E11ED2:
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer

		serverInfoContainer.SetData(local31) //(Nullable`1 d)
		this._SetPasswordFocus = local2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void GetServerRules(System.UInt32 ipAddressInt, System.UInt16 queryPort)

		UnityEngine.Debug.Log("GetServerRules ...") //(Object message)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules = this._ServerRules

		_ServerRules.Clear()
		ulong local5 = 0

		ProjectM.Auth.SteamPlatformSystem system = ProjectM.Auth.SteamPlatformSystem.GetSystem()
		System.Action`2<System.String,System.String> action = new System.Action`2<System.String,System.String>()

		action..ctor(this, {'OnRulesResponded' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action action2 = new System.Action()

		action2..ctor(this, {'OnRulesFailedToRespond' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action action3 = new System.Action()

		action3..ctor(this, {'OnRulesRefreshComplete' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		system.GetServerRules(ipAddressInt, queryPort, action, action2, action3) //(UInt32 ip, UInt16 port, Action`2 onRulesResponded, Action onRulesFailedToRespond, Action onRulesRefreshComplete)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnRulesResponded(System.String ruleKey, System.String ruleValue)

		System.String string = System.String.Concat("OnRulesResponded - ", ruleKey, " = ", ruleValue) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules = this._ServerRules
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules2 = this._ServerRules

		if (local7 == 0)
		    throw new System.NullReferenceException()
		    return
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnRulesFailedToRespond()

		UnityEngine.Debug.Log("OnRulesFailedToRespond !!!") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void OnRulesRefreshComplete()
		ulong local2 = 0
		System.Text.StringBuilder _DescriptionSB = this._DescriptionSB

		System.Text.StringBuilder stringBuilder = _DescriptionSB.Clear()
		ulong local6 = 0

		System.String string = System.String.Format("desc{0}", local7) //(String format, Object arg0)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules = this._ServerRules
		throw new System.NullReferenceException()

		if (local11 != 0)
		    System.Text.StringBuilder _DescriptionSB2 = this._DescriptionSB
		    System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules2 = this._ServerRules

		    System.String item = _ServerRules2.Item

		    System.Text.StringBuilder stringBuilder2 = _DescriptionSB2.Append(item) //(String value)
		    local6 += 1
		endif
        
		System.Text.StringBuilder _SettingsSB = this._SettingsSB

		System.Text.StringBuilder stringBuilder3 = _SettingsSB.Clear()

		System.String string2 = System.String.Format("settings{0}", local20) //(String format, Object arg0)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules3 = this._ServerRules
		throw new System.NullReferenceException()

		if (local24 == 0)
            goto INSN_181E10395
        endif
		System.Text.StringBuilder _SettingsSB2 = this._SettingsSB
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules4 = this._ServerRules

		System.String item2 = _ServerRules4.Item

		System.Text.StringBuilder stringBuilder4 = _SettingsSB2.Append(item2) //(String value)
		local6 += 1

		INSN_181E10395:
		System.Text.StringBuilder _SettingsSB3 = this._SettingsSB

		System.Int32 length = _SettingsSB3.Length

		if (length <= 0)
            goto INSN_181E10567
        endif
		System.Text.StringBuilder _SettingsSB4 = this._SettingsSB

		System.String string3 = _SettingsSB4.ToString()

		System.String string4 = string3.Replace("*", "=") //(String oldValue, String newValue)

		System.Byte[] byteArray = System.Convert.FromBase64String(string4) //(String s)
		ulong local39 = 0
		System.Int32 2 = 2

		..ctor()
		System.Int32 length2 = byteArray.Length
		ulong local41 = 0

		..ctor(local39, length2, local41) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Deserialize()

		..ctor()

		UnityEngine.Debug.LogError(local39) //(Object message)
		ulong local47 = 0

		INSN_181E10567:
		throw new System.NullReferenceException()

		if (local48 == 0)
            goto INSN_181E10621
        endif

		System.String item3 = local39.Item

		System.Boolean boolean = System.Boolean.TryParse(item3, local2) //(String value, Boolean& result)

		if (boolean == False)
            goto INSN_181E10621
        endif

		..ctor(local2) //(T value)

		INSN_181E10621:
		throw new System.NullReferenceException()

		if (local52 == 0)
            goto INSN_181E106DF
        endif

		System.String item4 = .Item

		System.Boolean boolean2 = System.Enum.TryParse<ProjectM.CastleHeartDamageMode>(item4, local2) //(String value, TEnum& result)

		if (boolean2 == False)
            goto INSN_181E106DF
        endif

		..ctor(local2) //(T value)

		INSN_181E106DF:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void UpdateConnectDiscovery()

		if ( != 0)
		    ulong local2 = 0

		    System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		    ulong local4 = 0
		    this._ConnectDiscoveryServer = local4
		    this._ConnectDiscoveryServer.has_value = local4
		endif
        
		ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient

		if (_DiscoveryClient == 0)
            goto INSN_181E118FC
        endif

		_DiscoveryClient.Update()

		if ( == 0)
            goto INSN_181E118FC
        endif
		ProjectM.Network.DiscoveryClient _DiscoveryClient2 = this._DiscoveryClient

		ProjectM.Network.ServerInfo value = .Value

		System.Boolean boolean = _DiscoveryClient2.TryGetServer()

		if (boolean == False)
            goto INSN_181E118EC
        endif

		if ( == 0)
            goto INSN_181E11753
        endif
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		  = boolean.

		INSN_181E11753:

		ProjectM.SaveFileData value2 = _Saves.Value
		System.String path = value2.Path
		  = value2.
		System.String sessionId = value2.SessionId
		ProjectM.ServerHostSettings hostSettings = value2.HostSettings
		  = value2.
		  = value2.
		  = value2.
		  = value2.

		if (value2 == 0)
            goto INSN_181E117F3
        endif
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		System.String m_Text = passwordInputField.m_Text

		INSN_181E117F3:

		Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		  = connectAddress.

		..ctor(m_Text) //(String source)

		ProjectM.UI.GameHelper.LaunchGame()
		ulong local29 = 0
		this._ConnectDiscoveryServer = local29
		this._ConnectDiscoveryServer.has_value = local29

		INSN_181E118EC:

		INSN_181E118FC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> list = new System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>()

		list..ctor()
		this._CachedServerListEntries = list
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>()

		list2..ctor()
		this._CachedContinueServerListEntries = list2
		this._SelectedSaveIndex = 4294967295
		this._Password = ""
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor()
		this._ServerRules = dictionary
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		this._DescriptionSB = stringBuilder
		System.Text.StringBuilder stringBuilder2 = new System.Text.StringBuilder()

		stringBuilder2..ctor()
		this._SettingsSB = stringBuilder2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void <Awake>b__34_0(System.String newVal)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		    TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField

		    passwordInputField.SetTextWithoutNotify()
		endif
        

		if ( == 0)
            goto INSN_181E11117
        endif
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		System.Int32 _SelectedSaveIndex = this._SelectedSaveIndex
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _Saves._items
		T t = _items[_SelectedSaveIndex]
		  = .
		local9 += 88
		local9.m_value = 0
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves2 = this._Saves

		_Saves2.set_Item()
		  = .
		  = .

		System.String string = System.IO.Path.Combine()
		ulong local16 = 0
		System.Int64 local18 = 1

		_SelectedSaveIndex.SaveToPath(string, local18, local16) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)

		INSN_181E11117:

		if ( == 0)
            goto INSN_181E11134
        endif
		this._Password = 0

		INSN_181E11134:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void <Awake>b__34_1(System.String newVal)

		if ( != 0)
		    ProjectM.UI.SimpleStunButton hostButton = this.HostButton

		    if ( != 0)

		        this.OnButtonClick_Host()
		    endif
            

		    if ( == 0)
                goto INSN_181E111D0
            endif
		    ProjectM.UI.SimpleStunButton joinButton = this.JoinButton

		    if ( == 0)
                goto INSN_181E111D0
            endif

		    this.OnButtonClick_Join()
		    return

		    INSN_181E111D0:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void <Awake>b__34_2(System.String newVal)

		if ( != 0)

		    System.Boolean boolean = System.Int32.TryParse()

		    if (boolean != False)
		        System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = this._Saves
		        System.Int32 _SelectedSaveIndex = this._SelectedSaveIndex
		        ulong local7 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _Saves._items
		        T t = _items[_SelectedSaveIndex]
		          = .

		        if (local2 > 60)
		        else

		            if (local2 < 1)
		            endif
                    
		            local7. = 1
		            System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves2 = this._Saves

		            _Saves2.set_Item()
		              = .
		              = .

		            System.String string = System.IO.Path.Combine()
		            ulong local14 = 0

		            this.SaveToPath(string, True, local14) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void <Awake>b__34_3()
		ProjectM.UI.Popup_ServerSettingDetails serverSettingsPopup = this.ServerSettingsPopup
		ProjectM.UI.SimplePopupBase _ActivePopup = this._ActivePopup
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ActivePopup, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimplePopupBase _ActivePopup2 = this._ActivePopup

		    _ActivePopup2.Close()
		endif
        

		ProjectM.UI.SimplePopupBase simplePopupBase = serverSettingsPopup.Show()
		this._ActivePopup = simplePopupBase
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView
	System.Void <Awake>b__34_4()
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.UI.ServerListSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.UI.ServerListSystem>()
		ProjectM.Shared.ServerHistory _ServerHistory = this._ServerHistory
		System.Int32 32 = 32
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries = _ServerHistory.Entries

		if (local2 < )
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries2 = _ServerHistory.Entries
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = entries2._items
		     local11 = _items[]

		    System.Boolean isIPv4 = local9.IsIPv4

		    if (isIPv4 != False)
		          = .
		          = .

		        System.String string = .ToString()
		        ulong local16 = 0

		        System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp(string, local2) //(String IP, UInt32& ip)

		        if (boolean != False)
		              = .
		            System.Int64 local18 = 1

		            existingSystem.PingServer(local2, local16, local18) //(UInt32 ip, UInt16 port, Boolean force)
		        endif
                
		        ProjectM.Shared.ServerHistory _ServerHistory2 = this._ServerHistory
		        local2 += 1
		         += 8
		    endif
            
		    ulong local21 = 0
		    System.Int64 local22 = 1

		    System.Boolean boolean2 = existingSystem.Refresh(local22, local21) //(Boolean force, Boolean initialRefresh)
		    return
		    throw new System.NullReferenceException()


