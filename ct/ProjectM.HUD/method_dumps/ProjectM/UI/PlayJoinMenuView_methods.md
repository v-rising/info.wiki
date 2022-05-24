Type: PlayJoinMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Single get_DiscoveyTime()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		return realtimeSinceStartup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void Awake()
		NewServerListEntryComponent serverListEntryPrefab = this.ServerListEntryPrefab
		UnityEngine.RectTransform serverListEntriesParent = this.ServerListEntriesParent
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> uI_Cache = new StunShared.UI.UI_Cache`1<NewServerListEntryComponent>()
		ulong local4 = 0
		System.Int32 -1 = 4294967295

		uI_Cache..ctor(serverListEntryPrefab, serverListEntriesParent, -1, local4) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		this._ServerListEntries = uI_Cache
		ProjectM.UI.SimpleStunButton mainStateBackButton = this.MainStateBackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = mainStateBackButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick_Back' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectStateBackButton = this.SelectStateBackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selectStateBackButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'OnButtonClick_Back' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton directConnectButton = this.DirectConnectButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = directConnectButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'OnButtonClick_DirectConnect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton joinButton = this.JoinButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = joinButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'OnButtonClick_Join' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton showMoreServersButton = this.ShowMoreServersButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = showMoreServersButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<Awake>b__99_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton advancedFiltersButton = this.AdvancedFiltersButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = advancedFiltersButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'<Awake>b__99_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectPvEButton = this.SelectPvEButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = selectPvEButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'<Awake>b__99_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectPvPButton = this.SelectPvPButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick8 = selectPvPButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'<Awake>b__99_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick8.AddListener(unityAction8) //(UnityAction call)
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		ProjectM.UI.SimpleStunButton moreDetailsButton = serverInfoContainer.MoreDetailsButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick9 = moreDetailsButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		unityAction9..ctor(this, {'<Awake>b__99_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick9.AddListener(unityAction9) //(UnityAction call)
		ProjectM.ServerInfoContainer serverInfoContainer2 = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField = serverInfoContainer2.PasswordInputField
		System.Int32 64 = 64

		passwordInputField.characterLimit = 64
		ProjectM.ServerInfoContainer serverInfoContainer3 = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField2 = serverInfoContainer3.PasswordInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = passwordInputField2.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction10 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction10..ctor(this, {'<Awake>b__99_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction10) //(UnityAction`1 call)
		ProjectM.ServerInfoContainer serverInfoContainer4 = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField3 = serverInfoContainer4.PasswordInputField
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = passwordInputField3.m_OnSubmit
		UnityEngine.Events.UnityAction`1<System.String> unityAction11 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction11..ctor(this, {'<Awake>b__99_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnSubmit.AddListener(unityAction11) //(UnityAction`1 call)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		System.String string = .ToString()

		list.Add(string) //(T item)

		System.String string2 = .ToString()

		list.Add(string2) //(T item)

		System.String string3 = .ToString()

		list.Add(string3) //(T item)
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown

		gameModeDropdown.AddOptions(list) //(List`1 options)
		TMPro.TMP_Dropdown gameModeDropdown2 = this.GameModeDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged2 = gameModeDropdown2.m_OnValueChanged

		m_OnValueChanged2.RemoveAllListeners()
		TMPro.TMP_Dropdown gameModeDropdown3 = this.GameModeDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged3 = gameModeDropdown3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction12 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction12..ctor(this, {'<Awake>b__99_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged3.AddListener(unityAction12) //(UnityAction`1 call)
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		StunLocalization.LocalizationKey lK_HardcoreAny = this.LK_HardcoreAny
		System.Int64 local81 = 1

		System.String string4 = StunLocalization.Localization.Get(lK_HardcoreAny, local81) //(LocalizationKey key, Boolean logIfNotExists)

		list2.Add(string4) //(T item)
		StunLocalization.LocalizationKey lK_HardcoreOn = this.LK_HardcoreOn
		System.Int64 local85 = 1

		System.String string5 = StunLocalization.Localization.Get(lK_HardcoreOn, local85) //(LocalizationKey key, Boolean logIfNotExists)

		list2.Add(string5) //(T item)
		StunLocalization.LocalizationKey lK_HardcoreOff = this.LK_HardcoreOff
		System.Int64 local89 = 1

		System.String string6 = StunLocalization.Localization.Get(lK_HardcoreOff, local89) //(LocalizationKey key, Boolean logIfNotExists)

		list2.Add(string6) //(T item)
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown

		hardcoreSettingDropdown.AddOptions(list2) //(List`1 options)
		TMPro.TMP_Dropdown hardcoreSettingDropdown2 = this.HardcoreSettingDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged4 = hardcoreSettingDropdown2.m_OnValueChanged

		m_OnValueChanged4.RemoveAllListeners()
		TMPro.TMP_Dropdown hardcoreSettingDropdown3 = this.HardcoreSettingDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged5 = hardcoreSettingDropdown3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction13 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction13..ctor(this, {'<Awake>b__99_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged5.AddListener(unityAction13) //(UnityAction`1 call)
		System.Collections.Generic.List`1<System.String> list3 = new System.Collections.Generic.List`1<System.String>()

		list3..ctor()
		StunLocalization.LocalizationKey lK_OrderByPriority = this.LK_OrderByPriority
		System.Int64 local102 = 1

		System.String string7 = StunLocalization.Localization.Get(lK_OrderByPriority, local102) //(LocalizationKey key, Boolean logIfNotExists)

		list3.Add(string7) //(T item)
		StunLocalization.LocalizationKey lK_OrderByName = this.LK_OrderByName
		System.Int64 local106 = 1

		System.String string8 = StunLocalization.Localization.Get(lK_OrderByName, local106) //(LocalizationKey key, Boolean logIfNotExists)

		list3.Add(string8) //(T item)
		StunLocalization.LocalizationKey lK_OrderByPlayers = this.LK_OrderByPlayers
		System.Int64 local110 = 1

		System.String string9 = StunLocalization.Localization.Get(lK_OrderByPlayers, local110) //(LocalizationKey key, Boolean logIfNotExists)

		list3.Add(string9) //(T item)
		TMPro.TMP_Dropdown orderByDropdown = this.OrderByDropdown

		orderByDropdown.AddOptions(list3) //(List`1 options)
		TMPro.TMP_Dropdown orderByDropdown2 = this.OrderByDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged6 = orderByDropdown2.m_OnValueChanged

		m_OnValueChanged6.RemoveAllListeners()
		TMPro.TMP_Dropdown orderByDropdown3 = this.OrderByDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged7 = orderByDropdown3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction14 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction14..ctor(this, {'<Awake>b__99_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged7.AddListener(unityAction14) //(UnityAction`1 call)
		System.Collections.Generic.List`1<System.String> list4 = new System.Collections.Generic.List`1<System.String>()

		list4..ctor()
		StunLocalization.LocalizationKey lK_ClanSizeAny = this.LK_ClanSizeAny
		System.Int64 local123 = 1

		System.String string10 = StunLocalization.Localization.Get(lK_ClanSizeAny, local123) //(LocalizationKey key, Boolean logIfNotExists)

		list4.Add(string10) //(T item)
		StunLocalization.LocalizationKey lK_ClanSizeSolo = this.LK_ClanSizeSolo
		System.Int64 local127 = 1

		System.String string11 = StunLocalization.Localization.Get(lK_ClanSizeSolo, local127) //(LocalizationKey key, Boolean logIfNotExists)

		list4.Add(string11) //(T item)
		StunLocalization.LocalizationKey lK_ClanSizeDuo = this.LK_ClanSizeDuo
		System.Int64 local131 = 1

		System.String string12 = StunLocalization.Localization.Get(lK_ClanSizeDuo, local131) //(LocalizationKey key, Boolean logIfNotExists)

		list4.Add(string12) //(T item)
		StunLocalization.LocalizationKey lK_ClanSizeSquad = this.LK_ClanSizeSquad
		System.Int64 local135 = 1

		System.String string13 = StunLocalization.Localization.Get(lK_ClanSizeSquad, local135) //(LocalizationKey key, Boolean logIfNotExists)

		list4.Add(string13) //(T item)
		TMPro.TMP_Dropdown clanSizeDropdown = this.ClanSizeDropdown

		clanSizeDropdown.AddOptions(list4) //(List`1 options)
		TMPro.TMP_Dropdown clanSizeDropdown2 = this.ClanSizeDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged8 = clanSizeDropdown2.m_OnValueChanged

		m_OnValueChanged8.RemoveAllListeners()
		TMPro.TMP_Dropdown clanSizeDropdown3 = this.ClanSizeDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged9 = clanSizeDropdown3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction15 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction15..ctor(this, {'<Awake>b__99_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged9.AddListener(unityAction15) //(UnityAction`1 call)
		TMPro.TMP_Dropdown latencyDropdown = this.LatencyDropdown
		System.Collections.Generic.List`1<ProjectM.UI.PlayJoinMenuView/LatencySetting> _LatencySettings = this._LatencySettings
		System.Func`2<ProjectM.UI.PlayJoinMenuView/LatencySetting,System.String> <>9__99_11 = ProjectM.UI.PlayJoinMenuView/<>c.<>9__99_11

		if (<>9__99_11 == 0)
		    ProjectM.UI.PlayJoinMenuView/<>c <>c = ProjectM.UI.PlayJoinMenuView/<>c.<>9
		    System.Func`2<ProjectM.UI.PlayJoinMenuView/LatencySetting,System.String> func = new System.Func`2<ProjectM.UI.PlayJoinMenuView/LatencySetting,System.String>()

		    func..ctor(<>c, {'<Awake>b__99_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.PlayJoinMenuView/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.UI.PlayJoinMenuView/LatencySetting> iEnumerable = System.Linq.Enumerable.Select<ProjectM.UI.PlayJoinMenuView/LatencySetting, System.String>(_LatencySettings, <>9__99_11) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.List`1<System.String> list5 = System.Linq.Enumerable.ToList<System.String>(iEnumerable) //(IEnumerable`1 source)

		latencyDropdown.AddOptions(list5) //(List`1 options)
		TMPro.TMP_Dropdown latencyDropdown2 = this.LatencyDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged10 = latencyDropdown2.m_OnValueChanged

		m_OnValueChanged10.RemoveAllListeners()
		TMPro.TMP_Dropdown latencyDropdown3 = this.LatencyDropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged11 = latencyDropdown3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction16 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction16..ctor(this, {'SetFilter_Latency' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged11.AddListener(unityAction16) //(UnityAction`1 call)
		System.Int32 2 = 2

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ServerBrowser.Filter.MaxLatencyIndex", 2) //(String key, Int32 defaultValue)
		this._LatencyIndex = int

		UnityEngine.PlayerPrefs.SetInt("ServerBrowser.Filter.MaxLatencyIndex", int) //(String key, Int32 value)
		TMPro.TMP_Dropdown latencyDropdown4 = this.LatencyDropdown

		latencyDropdown4.SetValueWithoutNotify(int) //(Int32 input)

		this.InitFilters()
		ProjectM.UI.SimpleStunButton refreshButton = this.RefreshButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick10 = refreshButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__99_12 = ProjectM.UI.PlayJoinMenuView/<>c.<>9__99_12

		if (<>9__99_12 != 0)
            goto INSN_1827796DA
        endif
		ProjectM.UI.PlayJoinMenuView/<>c <>c2 = ProjectM.UI.PlayJoinMenuView/<>c.<>9
		UnityEngine.Events.UnityAction unityAction17 = new UnityEngine.Events.UnityAction()

		unityAction17..ctor(<>c2, {'<Awake>b__99_12' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.PlayJoinMenuView/<>c.<>9 = unityAction17

		INSN_1827796DA:

		m_OnClick10.AddListener(unityAction17) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostServerButton = this.HostServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick11 = hostServerButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__99_13 = ProjectM.UI.PlayJoinMenuView/<>c.<>9__99_13

		if (<>9__99_13 != 0)
            goto INSN_1827797A6
        endif
		ProjectM.UI.PlayJoinMenuView/<>c <>c3 = ProjectM.UI.PlayJoinMenuView/<>c.<>9
		UnityEngine.Events.UnityAction unityAction18 = new UnityEngine.Events.UnityAction()

		unityAction18..ctor(<>c3, {'<Awake>b__99_13' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UI.PlayJoinMenuView/<>c.<>9 = unityAction18

		INSN_1827797A6:

		m_OnClick11.AddListener(unityAction18) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hostSoloOrCoopButton = this.HostSoloOrCoopButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick12 = hostSoloOrCoopButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__99_14 = ProjectM.UI.PlayJoinMenuView/<>c.<>9__99_14

		if (<>9__99_14 != 0)
            goto INSN_182779872
        endif
		ProjectM.UI.PlayJoinMenuView/<>c <>c4 = ProjectM.UI.PlayJoinMenuView/<>c.<>9
		UnityEngine.Events.UnityAction unityAction19 = new UnityEngine.Events.UnityAction()

		unityAction19..ctor(<>c4, {'<Awake>b__99_14' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		ProjectM.UI.PlayJoinMenuView/<>c.<>9 = unityAction19

		INSN_182779872:

		m_OnClick12.AddListener(unityAction19) //(UnityAction call)
		ProjectM.UI.SimpleStunButton advancedServerListButton = this.AdvancedServerListButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick13 = advancedServerListButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__99_15 = ProjectM.UI.PlayJoinMenuView/<>c.<>9__99_15

		if (<>9__99_15 != 0)
            goto INSN_18277993E
        endif
		ProjectM.UI.PlayJoinMenuView/<>c <>c5 = ProjectM.UI.PlayJoinMenuView/<>c.<>9
		UnityEngine.Events.UnityAction unityAction20 = new UnityEngine.Events.UnityAction()

		unityAction20..ctor(<>c5, {'<Awake>b__99_15' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 40
		ProjectM.UI.PlayJoinMenuView/<>c.<>9 = unityAction20

		INSN_18277993E:

		m_OnClick13.AddListener(unityAction20) //(UnityAction call)
		ProjectM.Network.DiscoveryClient discoveryClient = new ProjectM.Network.DiscoveryClient()

		discoveryClient..ctor()
		this._DiscoveryClient = discoveryClient
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> list6 = new System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>()

		list6..ctor()
		this._ConnectCheckServers = list6
		NewServerListEntryComponent serverListEntryPrefab2 = this.ServerListEntryPrefab
		StunScrollRect serverListScrollRect = this.ServerListScrollRect

		UnityEngine.Transform transform = serverListEntryPrefab2.transform

		if (transform == 0)
            goto INSN_1827799F7
        endif

		INSN_1827799F7:
		System.Int32 2 = 2

		serverListScrollRect.Initialize()
		ulong local201 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string14 = System.IO.Path.Combine(streamingAssetsPath, "Settings", "ServerListPrioritySettings.json") //(String path1, String path2, String path3)

		System.Boolean boolean = System.IO.File.Exists(string14) //(String path)

		if (boolean == False)
            goto INSN_182779AD2
        endif

		System.String string15 = System.IO.File.ReadAllText(string14) //(String path)

		ProjectM.UI.ServerListPrioritySettings serverListPrioritySettings = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.UI.ServerListPrioritySettings>()
		this.PrioritySettings = constant315
		System.Single recommendedPlayersWeight = serverListPrioritySettings.RecommendedPlayersWeight
		this.PrioritySettings.RecommendedPlayersWeight = recommendedPlayersWeight
		System.Int32 minimumRecPlayers = serverListPrioritySettings.MinimumRecPlayers
		this.PrioritySettings.MinimumRecPlayers = minimumRecPlayers
		System.Single recommendedPlayersRatio = serverListPrioritySettings.RecommendedPlayersRatio
		this.PrioritySettings.RecommendedPlayersRatio = recommendedPlayersRatio

		INSN_182779AD2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void InitFilters()
		ulong local2 = 0

		System.Boolean bool = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowOnlyWithCharacter", local2) //(String key, Boolean defaultValue)
		this._Filter_ShowOnlyWithCharacter = bool

		System.Boolean bool2 = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowPasswordProtected", True) //(String key, Boolean defaultValue)
		this._Filter_ShowPasswordProtected = bool2

		System.Boolean bool3 = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowEmpty", True) //(String key, Boolean defaultValue)
		this._Filter_ShowEmpty = bool3

		System.Boolean bool4 = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowFull", True) //(String key, Boolean defaultValue)
		this._Filter_ShowFull = bool4
		ulong local11 = 0

		System.Boolean bool5 = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowOnlyDedicated", local11) //(String key, Boolean defaultValue)
		this._Filter_ShowDedicated = bool5
		ulong local14 = 0

		System.Boolean bool6 = StunShared.UI.PlayerPrefsUtils.GetBool("ServerBrowser.Filter.ShowOnlyStandardSettings", local14) //(String key, Boolean defaultValue)
		UnityEngine.UI.Toggle showOnlyWithCharacterToggle = this.ShowOnlyWithCharacterToggle
		this._Filter_ShowStandardSettings = bool6
		System.Boolean _Filter_ShowOnlyWithCharacter = this._Filter_ShowOnlyWithCharacter

		showOnlyWithCharacterToggle.SetIsOnWithoutNotify(_Filter_ShowOnlyWithCharacter) //(Boolean value)
		UnityEngine.UI.Toggle showPasswordProtectedToggle = this.ShowPasswordProtectedToggle
		System.Boolean _Filter_ShowPasswordProtected = this._Filter_ShowPasswordProtected

		showPasswordProtectedToggle.SetIsOnWithoutNotify(_Filter_ShowPasswordProtected) //(Boolean value)
		UnityEngine.UI.Toggle showEmptyToggle = this.ShowEmptyToggle
		System.Boolean _Filter_ShowEmpty = this._Filter_ShowEmpty

		showEmptyToggle.SetIsOnWithoutNotify(_Filter_ShowEmpty) //(Boolean value)
		UnityEngine.UI.Toggle showFullToggle = this.ShowFullToggle
		System.Boolean _Filter_ShowFull = this._Filter_ShowFull

		showFullToggle.SetIsOnWithoutNotify(_Filter_ShowFull) //(Boolean value)
		UnityEngine.UI.Toggle showDedicated = this.ShowDedicated
		System.Boolean _Filter_ShowDedicated = this._Filter_ShowDedicated

		showDedicated.SetIsOnWithoutNotify(_Filter_ShowDedicated) //(Boolean value)
		UnityEngine.UI.Toggle showStandardSettings = this.ShowStandardSettings
		System.Boolean _Filter_ShowStandardSettings = this._Filter_ShowStandardSettings

		showStandardSettings.SetIsOnWithoutNotify(_Filter_ShowStandardSettings) //(Boolean value)
		UnityEngine.UI.Toggle showOnlyWithCharacterToggle2 = this.ShowOnlyWithCharacterToggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = showOnlyWithCharacterToggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'<InitFilters>b__100_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged.AddListener(unityAction) //(UnityAction`1 call)
		UnityEngine.UI.Toggle showPasswordProtectedToggle2 = this.ShowPasswordProtectedToggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = showPasswordProtectedToggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'<InitFilters>b__100_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged2.AddListener(unityAction2) //(UnityAction`1 call)
		UnityEngine.UI.Toggle showEmptyToggle2 = this.ShowEmptyToggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged3 = showEmptyToggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'<InitFilters>b__100_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged3.AddListener(unityAction3) //(UnityAction`1 call)
		UnityEngine.UI.Toggle showFullToggle2 = this.ShowFullToggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged4 = showFullToggle2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'<InitFilters>b__100_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged4.AddListener(unityAction4) //(UnityAction`1 call)
		UnityEngine.UI.Toggle showDedicated2 = this.ShowDedicated
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged5 = showDedicated2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'<InitFilters>b__100_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged5.AddListener(unityAction5) //(UnityAction`1 call)
		UnityEngine.UI.Toggle showStandardSettings2 = this.ShowStandardSettings
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged6 = showStandardSettings2.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'<InitFilters>b__100_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged6.AddListener(unityAction6) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetBool(System.Boolean& filter, System.Boolean v, System.String prefsKey)
		filter.m_value = v

		StunShared.UI.PlayerPrefsUtils.SetBool(prefsKey, v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetFilter_GameMode(ProjectM.GameModeTypeFilter gameMode)
		this._Filter_GameMode = gameMode
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown

		gameModeDropdown.SetValueWithoutNotify()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetFilter_HardCore(ProjectM.UI.FilterSetting setting)
		this._Filter_HardCore = setting
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown

		hardcoreSettingDropdown.SetValueWithoutNotify()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetServerListSorting(ProjectM.UI.ServerListSorting setting)
		this._ServerListSorting = setting
		TMPro.TMP_Dropdown orderByDropdown = this.OrderByDropdown

		orderByDropdown.SetValueWithoutNotify()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetClanSizeFilter(ProjectM.UI.ClanSizeFilterSetting setting)
		this._Filter_ClanSize = setting
		TMPro.TMP_Dropdown clanSizeDropdown = this.ClanSizeDropdown

		clanSizeDropdown.SetValueWithoutNotify()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetFilter_Latency(System.Int32 index)
		this._LatencyIndex = index

		UnityEngine.PlayerPrefs.SetInt("ServerBrowser.Filter.MaxLatencyIndex", index) //(String key, Int32 value)
		TMPro.TMP_Dropdown latencyDropdown = this.LatencyDropdown

		latencyDropdown.SetValueWithoutNotify(index) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void SetState(ProjectM.UI.JoinMenuState newState)
		this._ViewState = newState
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlayJoinMenuView>(this, local4) //(TContext inputContext, Int32 order)
		ulong local5 = 0
		this._ActivePopup = local5
		UnityEngine.RectTransform popupParentNode = this.PopupParentNode

		UnityEngine.Transform transform = popupParentNode.transform

		System.Int32 childCount = transform.childCount

		if (local5 < childCount)

		    UnityEngine.Transform child = transform.GetChild(local5) //(Int32 index)

		    [instruction error - managed method being called is null]
		    local5 += 1
		endif
        

		this.InitInitData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void InitInitData()
		ulong local2 = 0
		ulong local3 = 0
		ulong local5 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager
		System.Int64 local9 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PlayJoinMenuView/InitData>()
		local10[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.UI.PlayJoinMenuView/InitData> nativeArray2 = .ToComponentDataArray<ProjectM.UI.PlayJoinMenuView/InitData>()

		if (local3 < )

		    Unity.Entities.EntityManager entityManager2 = defaultWorld.EntityManager

		    .DestroyEntity()
		    local3 += 1
		endwhile
        
		goto INSN_18277A45C
        
		System.Int32 1 = 1
		else
		local3 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local3 != 0)
        goto INSN_18277A6E1
    endif

		if (local3 == 0)
        goto INSN_18277A4A1
    endif
		System.Int32 -1 = 4294967295

		if ( != 202)
        goto INSN_18277A4A1
    endif

		INSN_18277A4A1:
		System.Int32 1 = 1
		throw new System.MissingMethodException()

		if (constant35 != 0)
        goto INSN_18277A6EC
    endif

		if (local3 == 0)
        goto INSN_18277A4EB
    endif
		System.Int32 -1 = 4294967295

		if ( != 202)
        goto INSN_18277A4EB
    endif

		INSN_18277A4EB:
		System.Int32 1 = 1

		.Dispose()

		if (constant44 != 0)
        goto INSN_18277A6F7
    endif

		.SetValueWithoutNotify(local4) //(Int32 input)

		if (local2 != 0)
        goto INSN_18277A65E
    endif
		. = 1

		if (local2 == 0)
        goto INSN_18277A612
    endif

		if (local2 == 0)
        goto INSN_18277A5CE
    endif

		if (local2 != 1)
        goto INSN_18277A5BB
    endif
		System.Int64 local32 = 2

		local2.SetValueWithoutNotify(local32) //(Int32 input)

		local2.SetValueWithoutNotify(1) //(Int32 input)

		INSN_18277A5BB:
		return

		INSN_18277A5CE:
		System.Int64 local35 = 2

		local2.SetValueWithoutNotify(local35) //(Int32 input)

		INSN_18277A612:

		local2.SetValueWithoutNotify(1) //(Int32 input)

		INSN_18277A65E:
		. = 0
		ulong local41 = 0

		local2.SetValueWithoutNotify(local41) //(Int32 input)
		ulong local43 = 0

		local2.SetValueWithoutNotify(local43) //(Int32 input)
		throw new System.NullReferenceException()

		INSN_18277A6E1:

		INSN_18277A6EC:

		INSN_18277A6F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void OnButtonClick_Back()

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void OnButtonClick_DirectConnect()
		ProjectM.UI.Popup_DirectConnect directConnectPopup = this.DirectConnectPopup

		this.OpenPopup(directConnectPopup) //(SimplePopupBase popup)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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

		    if (constant10 != 0)

		        T value2 = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        T value3 = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean = ProjectM.Network.ServerInfo.TryCreate()

		        if (boolean != False)

		            T value4 = .Value
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (value4 != 0)
		                ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		                TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		            endif
                    

		            T value5 = .Value
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            T value6 = .Value
		            ulong local24 = 0
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4("", local24) //(String address, UInt16 port)
		              = connectAddress.

		            Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		              = fixedString128.

		            ProjectM.UI.GameHelper.LaunchGame()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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

		            ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void GoBack()

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void Update()
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 enumeratorInstance = new ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		UnityEngine.RectTransform selectContentNode = this.SelectContentNode
		System.Boolean local7 = this._ViewState == local2

		StunShared.UI.UIHelper.SetActive(selectContentNode, local7) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform mainContentNode = this.MainContentNode
		System.Boolean local10 = this._ViewState == 1

		StunShared.UI.UIHelper.SetActive(mainContentNode, local10) //(RectTransform transform, Boolean isActive)

		this.UpdateConnectDiscovery()
		ulong local13 = 0

		ProjectM.UI.ServerListSystem system = ProjectM.UI.ServerListSystem.GetSystem()
		enumeratorInstance.serverListSystem = system
		ProjectM.GameModeTypeFilter _Filter_GameMode = this._Filter_GameMode
		System.Int64 local16 = 2
		this.PrioritySettings = _Filter_GameMode
		TMPro.TMP_InputField searchInput = this.SearchInput
		System.UInt32 local21 = local16 - 1

		if (this._ShowOnlyRecommended == local2)
		    System.Collections.Generic.List`1<ProjectM.UI.PlayJoinMenuView/LatencySetting> _LatencySettings = this._LatencySettings
		    System.Int32 _size = _LatencySettings._size
		    System.Int32 _LatencyIndex = this._LatencyIndex
		    System.Int32 local27 = _size - 1
		    if (local27 >= _LatencyIndex) local27 = _LatencyIndex
		    ulong local28 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local27 += 2
		    local27 += local27
		endif
        
		ulong local30 = 0

		System.Boolean isRefreshing = local21.IsRefreshing()

		if (this._ShowOnlyRecommended == local2)
            goto INSN_18277C68A
        endif

		INSN_18277C68A:
		ProjectM.UI.ServerListSorting _ServerListSorting = this._ServerListSorting

		local21..ctor(local30) //(T value)
		ulong local36 = 0
		System.Int32 minimumRecPlayers = this.PrioritySettings.MinimumRecPlayers

		local21..ctor(local30) //(T value)

		if (this._PreviousIsRefreshing == local2)
            goto INSN_18277C794
        endif
		System.Boolean local41 = isRefreshing == False

		INSN_18277C794:
		System.Int32 local42 = _ServerListSorting.value__

		local41.GetFilteredServerListEntries()
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _FilteredServerListEntries = this._FilteredServerListEntries

		_FilteredServerListEntries.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedServerListEntries = this._CachedServerListEntries
		ulong local47 = 0
		ulong local49 = 0
		ulong local50 = 0

		while (local47 < )
		      = _CachedServerListEntries.
		      = _CachedServerListEntries.
		      = _CachedServerListEntries.
		      = _CachedServerListEntries.
		      = _CachedServerListEntries.
		      = _CachedServerListEntries.

		    if (this._ShowOnlyRecommended != local2)

		        if (constant52 == 0)
                    goto INSN_18277CAAD
                endif

		        if (local49 >= 9)
                    goto INSN_18277CAC9
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _FilteredServerListEntries2 = this._FilteredServerListEntries
		    local49 += 1

		    _FilteredServerListEntries2.Add()
		    System.String _SelectedSession = this._SelectedSession

		    [instruction error - managed method being called is null]

		    if (_CachedServerListEntries == 0)
                goto INSN_18277CAA6
            endif
		    ulong local56 = 0

		    _SelectedSession..ctor(local56) //(T value)
		    T[] _items = _CachedServerListEntries._items
		    this._SelectedEntry = constant59
		    System.Object _syncRoot = _CachedServerListEntries._syncRoot
		    this._SelectedEntry = _items
		      = _CachedServerListEntries.
		    this._SelectedEntry = _syncRoot
		      = _CachedServerListEntries.
		    this._SelectedEntry = _items
		      = _CachedServerListEntries.
		    this._SelectedEntry = _syncRoot
		      = _CachedServerListEntries.
		    this._SelectedEntry = _items
		      = _CachedServerListEntries.
		    this._SelectedEntry = _syncRoot
		      = _CachedServerListEntries.
		    this._SelectedEntry = _items
		      = _CachedServerListEntries.
		    this._SelectedEntry = _syncRoot
		    this._SelectedEntry = _items

		    INSN_18277CAA6:

		    INSN_18277CAAD:
		    System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _CachedServerListEntries2 = this._CachedServerListEntries
		    local50 += 1
		    local47 = local50
		endwhile
        
		LocalizedText serversCountText = this.ServersCountText

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		serversCountText.SetKeyValue()
		LocalizedText serversCountText2 = this.ServersCountText
		ulong local70 = 0

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		System.Type _ValueType = localizedKeyValue2._ValueType

		serversCountText2.SetKeyValue()

		if (this._ShowOnlyRecommended != local2)
            goto INSN_18277CB88
        endif

		if (local49 != 0)
            goto INSN_18277CB88
        endif
		System.Boolean local77 = isRefreshing == False

		INSN_18277CB88:
		ulong local78 = 0
		LocalizedText noServerAvailableText = this.NoServerAvailableText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(noServerAvailableText, local78) //(T behaviour, Boolean isActive)

		if (this._ShowOnlyRecommended == local2)
            goto INSN_18277CBB7
        endif

		if (local49 != 0)
            goto INSN_18277CBB7
        endif
		System.Boolean local81 = isRefreshing == False

		INSN_18277CBB7:
		ulong local82 = 0
		UnityEngine.RectTransform noRecommendedServersAvailable = this.NoRecommendedServersAvailable

		StunShared.UI.UIHelper.SetActive(noRecommendedServersAvailable, local82) //(RectTransform transform, Boolean isActive)
		ulong local85 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		ulong local89 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor

		if (isEditor == False)
            goto INSN_18277CBFC
        endif
		System.Int64 local91 = 1

		INSN_18277CBFC:

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace()

		if (isNullOrWhiteSpace == False)
            goto INSN_18277CC0F
        endif
		ulong local94 = 0

		INSN_18277CC0F:

		System.String fullPath = System.IO.Path.GetFullPath(local94) //(String path)

		System.Boolean boolean = System.IO.File.Exists(fullPath) //(String path)
		ProjectM.UI.SimpleStunButton hostSoloOrCoopButton = this.HostSoloOrCoopButton

		hostSoloOrCoopButton.interactable = boolean
		ProjectM.UI.SimpleStunButton hostServerButton = this.HostServerButton

		hostServerButton.interactable = boolean
		UnityEngine.RectTransform serverListHeaders = this.ServerListHeaders
		System.Boolean local104 = local49 != 0

		StunShared.UI.UIHelper.SetActive(serverListHeaders, local104) //(RectTransform transform, Boolean isActive)
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _FilteredServerListEntries3 = this._FilteredServerListEntries
		StunScrollRect serverListScrollRect = this.ServerListScrollRect
		System.Int32 _size2 = _FilteredServerListEntries3._size

		serverListScrollRect.Refresh(_size2, local2, local70) //(Int32 entriesCount, Int32& minIndex, Int32& maxIndex)
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries = this._ServerListEntries

		_ServerListEntries.StartUpdate()
		System.Int64 local110 = local2 * 152
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _FilteredServerListEntries4 = this._FilteredServerListEntries

		if (local2 >= )
            goto INSN_18277CF85
        endif
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_1 enumeratorInstance2 = new ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_1()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> _FilteredServerListEntries5 = this._FilteredServerListEntries
		ulong local115 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = _FilteredServerListEntries5._items
		ulong local117 = 0
		T t = _items2[local110]
		enumeratorInstance2.data = t
		enumeratorInstance2. = _ValueType
		enumeratorInstance2. = t
		enumeratorInstance2. = _ValueType
		enumeratorInstance2. = t
		enumeratorInstance2. = _ValueType
		enumeratorInstance2. = t
		enumeratorInstance2. = _ValueType
		enumeratorInstance2. = t
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries2 = this._ServerListEntries
		ulong local120 = 0

		System.Boolean element = _ServerListEntries2.GetElement(local117, local120) //(T& element, Int32 index)

		if (element == False)
            goto INSN_18277CEC8
        endif
		System.Action`1<NewServerListEntryComponent> action = new System.Action`1<NewServerListEntryComponent>()

		action..ctor(enumeratorInstance2, {'<Update>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals1 = enumeratorInstance2.CS$<>8__locals1
		System.Action`1<NewServerListEntryComponent> <>9__1 = cS$<>8__locals1.<>9__1

		if (<>9__1 != 0)
            goto INSN_18277CEA0
        endif
		System.Action`1<NewServerListEntryComponent> action2 = new System.Action`1<NewServerListEntryComponent>()

		action2..ctor(cS$<>8__locals1, {'<Update>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		cS$<>8__locals1.<>9__1 = action2

		INSN_18277CEA0:
		ulong local126 = 0

		enumeratorInstance.Initialize(action2, action2, local126) //(Action`1 onClick, Action`1 onDoubleClick, Action`1 onDeleteClicked)

		INSN_18277CEC8:
		  = enumeratorInstance2.
		System.String _SelectedSession2 = this._SelectedSession

		[instruction error - managed method being called is null]
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.
		  = enumeratorInstance2.

		_SelectedSession2.RefreshData()
		local2 += 1
		local110 += 152

		INSN_18277CF85:
		StunShared.UI.UI_Cache`1<NewServerListEntryComponent> _ServerListEntries3 = this._ServerListEntries

		_ServerListEntries3.EndUpdate()
		UnityEngine.RectTransform standardContentRect = this.StandardContentRect
		System.Boolean local134 = this._ShowOnlyRecommended == False

		StunShared.UI.UIHelper.SetActive(standardContentRect, local134) //(RectTransform transform, Boolean isActive)
		System.Boolean _ShowOnlyRecommended = this._ShowOnlyRecommended
		UnityEngine.RectTransform recommendedOnlyContentRect = this.RecommendedOnlyContentRect

		StunShared.UI.UIHelper.SetActive(recommendedOnlyContentRect, _ShowOnlyRecommended) //(RectTransform transform, Boolean isActive)
		System.Boolean _ShowAdvancedFilters = this._ShowAdvancedFilters
		UnityEngine.RectTransform advancedFiltersRect = this.AdvancedFiltersRect

		StunShared.UI.UIHelper.SetActive(advancedFiltersRect, _ShowAdvancedFilters) //(RectTransform transform, Boolean isActive)
		UnityEngine.UI.Image refreshImage = this.RefreshImage

		StunShared.UI.UIHelper.SetActive(refreshImage, local110) //(MonoBehaviour behaviour, Boolean isActive)
		ulong local144 = 0

		System.Boolean isRefreshing2 = .IsRefreshing()
		LocalizedText refreshButtonText = this.RefreshButtonText

		if (isRefreshing2 != False)
            goto INSN_18277D02B
        endif

		INSN_18277D02B:

		refreshButtonText.Set(local144) //(LocalizationKey localizationKey)

		this.UpdateServerInfoView()
		ProjectM.UI.SimpleStunButton joinButton = this.JoinButton

		if ( == 0)
            goto INSN_18277D0D1
        endif

		if ( != 0)
            goto INSN_18277D0D1
        endif

		T value = this.Value
		  = .

		if (value != 0)
            goto INSN_18277D09A
        endif

		INSN_18277D09A:
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField
		System.String m_Text = passwordInputField.m_Text

		[instruction error - managed method being called is null]
		System.Boolean local159 = serverInfoContainer == 0

		INSN_18277D0D1:
		ulong local160 = 0

		joinButton.interactable = local160
		ProjectM.UI.Popup_ServerSettingDetails serverSettingDetailsPopup = this.ServerSettingDetailsPopup
		ProjectM.UI.SimpleStunButton directConnectButton = this.DirectConnectButton
		System.Boolean local165 = this._ShowOnlyRecommended == False
		this._PreviousIsRefreshing = local110

		StunShared.UI.UIHelper.SetActive(directConnectButton, local165) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.SimpleStunButton refreshButton = this.RefreshButton
		System.Boolean local168 = this._ShowOnlyRecommended == False

		StunShared.UI.UIHelper.SetActive(refreshButton, local168) //(MonoBehaviour behaviour, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void UpdateServerInfoView()
		ulong local2 = 0
		System.Int32 80 = 80
		ulong local4 = 0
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
		    System.String _Password = this._Password
		    System.Boolean local15 = isNullOrEmpty == False
		    System.Boolean _SetPasswordFocus = this._SetPasswordFocus

		    ..ctor(_Password) //(T value)
		    System.Nullable`1<ProjectM.CastleHeartDamageMode> _CastleHeartDamageMode = this._CastleHeartDamageMode
		    System.Nullable`1<System.Boolean> _BloodBoundEnabled = this._BloodBoundEnabled

		    ..ctor(_Password) //(T value)
		endif
        
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer

		serverInfoContainer.SetData(local4) //(Nullable`1 d)
		this._SetPasswordFocus = local2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void OnRulesFailedToRespond()

		UnityEngine.Debug.Log("OnRulesFailedToRespond !!!") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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
            goto INSN_18277AF25
        endif
		System.Text.StringBuilder _SettingsSB2 = this._SettingsSB
		System.Collections.Generic.Dictionary`2<System.String,System.String> _ServerRules4 = this._ServerRules

		System.String item2 = _ServerRules4.Item

		System.Text.StringBuilder stringBuilder4 = _SettingsSB2.Append(item2) //(String value)
		local6 += 1

		INSN_18277AF25:
		System.Text.StringBuilder _SettingsSB3 = this._SettingsSB

		System.Int32 length = _SettingsSB3.Length

		if (length <= 0)
            goto INSN_18277B0F7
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

		INSN_18277B0F7:
		throw new System.NullReferenceException()

		if (local48 == 0)
            goto INSN_18277B1B1
        endif

		System.String item3 = local39.Item

		System.Boolean boolean = System.Boolean.TryParse(item3, local2) //(String value, Boolean& result)

		if (boolean == False)
            goto INSN_18277B1B1
        endif

		..ctor(local2) //(T value)

		INSN_18277B1B1:
		throw new System.NullReferenceException()

		if (local52 == 0)
            goto INSN_18277B26F
        endif

		System.String item4 = .Item

		System.Boolean boolean2 = System.Enum.TryParse<ProjectM.CastleHeartDamageMode>(item4, local2) //(String value, TEnum& result)

		if (boolean2 == False)
            goto INSN_18277B26F
        endif

		..ctor(local2) //(T value)

		INSN_18277B26F:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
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
            goto INSN_18277BE3C
        endif

		_DiscoveryClient.Update()

		if ( == 0)
            goto INSN_18277BE3C
        endif
		ProjectM.Network.DiscoveryClient _DiscoveryClient2 = this._DiscoveryClient

		ProjectM.Network.ServerInfo value = .Value

		System.Boolean boolean = _DiscoveryClient2.TryGetServer()

		if (boolean == False)
            goto INSN_18277BE2C
        endif

		T value2 = .Value
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (value2 == 0)
            goto INSN_18277BD48
        endif
		ProjectM.ServerInfoContainer serverInfoContainer = this.ServerInfoContainer
		TMPro.TMP_InputField passwordInputField = serverInfoContainer.PasswordInputField

		INSN_18277BD48:

		Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		  = fixedString128.

		ProjectM.UI.GameHelper.LaunchGame()
		ulong local30 = 0
		this._ConnectDiscoveryServer = local30
		this._ConnectDiscoveryServer.has_value = local30

		INSN_18277BE2C:

		INSN_18277BE3C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void UpdateState()
		UnityEngine.RectTransform selectContentNode = this.SelectContentNode
		System.Boolean local2 = this._ViewState == 0

		StunShared.UI.UIHelper.SetActive(selectContentNode, local2) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform mainContentNode = this.MainContentNode
		System.Boolean local5 = this._ViewState == 1

		StunShared.UI.UIHelper.SetActive(mainContentNode, local5) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> list = new System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>()

		list..ctor()
		this._CachedServerListEntries = list
		System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>()

		list2..ctor()
		this._FilteredServerListEntries = list2
		this._ShowOnlyRecommended = True
		this._Filter_HardCore = 2
		this._Password = ""
		System.Collections.Generic.List`1<ProjectM.UI.PlayJoinMenuView/LatencySetting> list3 = new System.Collections.Generic.List`1<ProjectM.UI.PlayJoinMenuView/LatencySetting>()

		list3..ctor()

		list3.Add()

		list3.Add()

		list3.Add()

		list3.Add()

		list3.Add()

		list3.Add()

		list3.Add()
		this._LatencySettings = list3
		this.PrioritySettings = constant48
		this.PrioritySettings.RecommendedPlayersWeight = constant50
		this.PrioritySettings.MinimumRecPlayers = constant48
		this.PrioritySettings.RecommendedPlayersRatio = constant49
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
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_0()
		ulong local1 = 0
		this._Filter_ShowEmpty = True
		this._Filter_GameMode = local1
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown
		ulong local4 = 0

		gameModeDropdown.SetValueWithoutNotify(local4) //(Int32 input)
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown
		this._Filter_HardCore = local1
		ulong local7 = 0

		hardcoreSettingDropdown.SetValueWithoutNotify(local7) //(Int32 input)
		TMPro.TMP_Dropdown clanSizeDropdown = this.ClanSizeDropdown
		this._Filter_ClanSize = local1
		ulong local10 = 0

		clanSizeDropdown.SetValueWithoutNotify(local10) //(Int32 input)
		this._ShowOnlyRecommended = local1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_1()
		this._ShowAdvancedFilters = True
		ProjectM.UI.SimpleStunButton advancedFiltersButton = this.AdvancedFiltersButton
		ulong local3 = 0

		StunShared.UI.UIHelper.SetActive(advancedFiltersButton, local3) //(MonoBehaviour behaviour, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_2()
		this._ViewState = 1
		this._Filter_GameMode = 1
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown

		gameModeDropdown.SetValueWithoutNotify(1) //(Int32 input)
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown
		this._Filter_HardCore = 2
		System.Int32 2 = 2

		hardcoreSettingDropdown.SetValueWithoutNotify(2) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_3()
		this._ViewState = 1
		this._Filter_GameMode = 2
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown

		gameModeDropdown.SetValueWithoutNotify(2) //(Int32 input)
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown
		this._Filter_HardCore = 2

		hardcoreSettingDropdown.SetValueWithoutNotify(2) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_4()
		ProjectM.UI.Popup_ServerSettingDetails serverSettingDetailsPopup = this.ServerSettingDetailsPopup

		this.OpenPopup(serverSettingDetailsPopup) //(SimplePopupBase popup)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_5(System.String newVal)

		if ( != 0)
		    this._Password = newVal
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_6(System.String newVal)

		if ( != 0)
		    ProjectM.UI.SimpleStunButton joinButton = this.JoinButton

		    if ( != 0)

		        this.OnButtonClick_Join()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_7(System.Int32 index)
		this._Filter_GameMode = index
		TMPro.TMP_Dropdown gameModeDropdown = this.GameModeDropdown

		gameModeDropdown.SetValueWithoutNotify(index) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_8(System.Int32 index)
		this._Filter_HardCore = index
		TMPro.TMP_Dropdown hardcoreSettingDropdown = this.HardcoreSettingDropdown

		hardcoreSettingDropdown.SetValueWithoutNotify(index) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_9(System.Int32 index)
		this._ServerListSorting = index
		TMPro.TMP_Dropdown orderByDropdown = this.OrderByDropdown

		orderByDropdown.SetValueWithoutNotify(index) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <Awake>b__99_10(System.Int32 index)
		this._Filter_ClanSize = index
		TMPro.TMP_Dropdown clanSizeDropdown = this.ClanSizeDropdown

		clanSizeDropdown.SetValueWithoutNotify(index) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_0(System.Boolean v)
		this._Filter_ShowOnlyWithCharacter = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowOnlyWithCharacter", v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_1(System.Boolean v)
		this._Filter_ShowPasswordProtected = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowPasswordProtected", v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_2(System.Boolean v)
		this._Filter_ShowEmpty = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowEmpty", v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_3(System.Boolean v)
		this._Filter_ShowFull = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowFull", v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_4(System.Boolean v)
		this._Filter_ShowDedicated = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowOnlyDedicated", v) //(String key, Boolean val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView
	System.Void <InitFilters>b__100_5(System.Boolean v)
		this._Filter_ShowStandardSettings = v

		StunShared.UI.PlayerPrefsUtils.SetBool("ServerBrowser.Filter.ShowOnlyStandardSettings", v) //(String key, Boolean val)
		return


