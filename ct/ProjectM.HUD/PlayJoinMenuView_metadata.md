Type: ProjectM.UI.PlayJoinMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.PlayJoinMenuView/InitData
		ProjectM.UI.PlayJoinMenuView/LatencySetting
		ProjectM.UI.PlayJoinMenuView/<>c
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_1

	Static Field: PREFS_SHOW_ONLY_WITH_CHARACTER
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowOnlyWithCharacter

	Static Field: PREFS_SHOW_ONLY_STANDARD_SETTINGS
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowOnlyStandardSettings

	Static Field: PREFS_SHOW_PASSWORD_PROTECTED
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowPasswordProtected

	Static Field: PREFS_SHOW_EMPTY
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowEmpty

	Static Field: PREFS_SHOW_FULL
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowFull

	Static Field: PREFS_MAX_LATENCY
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.MaxLatencyIndex

	Static Field: PREFS_SHOW_ONLY_DEDICATED
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerBrowser.Filter.ShowOnlyDedicated

	Field: MainStateBackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SelectStateBackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DirectConnectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: JoinButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ShowMoreServersButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AdvancedFiltersButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RefreshButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: RefreshButtonText
		Type: LocalizedText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LK_Refresh
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LK_StopRefresh
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RefreshImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HostSoloOrCoopButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HostServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x88
		Has Default: False

	Field: AdvancedServerListButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ServerInfoContainer
		Type: ProjectM.ServerInfoContainer
		Offset in Defining Type: 0x98
		Has Default: False

	Field: SelectPvEButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: SelectPvPButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: SelectPvPlusButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ShowOnlyWithCharacterToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ShowPasswordProtectedToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: ShowEmptyToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: ShowFullToggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ShowDedicated
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ShowStandardSettings
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: MainContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: SelectContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: PopupParentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: RecommendedOnlyContentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x100
		Has Default: False

	Field: StandardContentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x108
		Has Default: False

	Field: AdvancedFiltersRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LK_GameMode_Any
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: LK_GameMode_PvE
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LK_GameMode_PvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: DirectConnectPopup
		Type: ProjectM.UI.Popup_DirectConnect
		Offset in Defining Type: 0x148
		Has Default: False

	Field: ServerSettingDetailsPopup
		Type: ProjectM.UI.Popup_ServerSettingDetails
		Offset in Defining Type: 0x150
		Has Default: False

	Field: SearchInput
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x158
		Has Default: False

	Field: GameModeDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x160
		Has Default: False

	Field: HardcoreSettingDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x168
		Has Default: False

	Field: OrderByDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x170
		Has Default: False

	Field: ClanSizeDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LatencyDropdown
		Type: TMPro.TMP_Dropdown
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LK_HardcoreOn
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: LK_HardcoreOff
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: LK_HardcoreAny
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: LK_OrderByPriority
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: LK_OrderByName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: LK_OrderByPlayers
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: LK_ClanSizeAny
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: LK_ClanSizeSolo
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: LK_ClanSizeDuo
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x208
		Has Default: False

	Field: LK_ClanSizeSquad
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x218
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _ActivePopup
		Type: ProjectM.UI.SimplePopupBase
		Offset in Defining Type: 0x230
		Has Default: False

	Field: _DiscoveryClient
		Type: ProjectM.Network.DiscoveryClient
		Offset in Defining Type: 0x238
		Has Default: False

	Field: _DiscoveryStartTime
		Type: System.Single
		Offset in Defining Type: 0x240
		Has Default: False

	Field: _ConnectDiscoveryServer
		Type: System.Nullable`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _CachedServerListEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x258
		Has Default: False

	Field: _FilteredServerListEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x260
		Has Default: False

	Field: _ServerListEntries
		Type: StunShared.UI.UI_Cache`1<NewServerListEntryComponent>
		Offset in Defining Type: 0x268
		Has Default: False

	Field: ServerListScrollRect
		Type: StunScrollRect
		Offset in Defining Type: 0x270
		Has Default: False

	Field: ServerListEntryPrefab
		Type: NewServerListEntryComponent
		Offset in Defining Type: 0x278
		Has Default: False

	Field: ServerListEntriesParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x280
		Has Default: False

	Field: ServersCountText
		Type: LocalizedText
		Offset in Defining Type: 0x288
		Has Default: False

	Field: NoServerAvailableText
		Type: LocalizedText
		Offset in Defining Type: 0x290
		Has Default: False

	Field: NoRecommendedServersAvailable
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x298
		Has Default: False

	Field: ServerListHeaders
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: _SelectedSession
		Type: System.String
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: _ShowOnlyRecommended
		Type: System.Boolean
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: _ShowAdvancedFilters
		Type: System.Boolean
		Offset in Defining Type: 0x2B1
		Has Default: False

	Field: _ViewState
		Type: ProjectM.UI.JoinMenuState
		Offset in Defining Type: 0x2B4
		Has Default: False

	Field: _Filter_GameMode
		Type: ProjectM.GameModeTypeFilter
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: _Filter_HardCore
		Type: ProjectM.UI.FilterSetting
		Offset in Defining Type: 0x2BC
		Has Default: False

	Field: _Filter_ClanSize
		Type: ProjectM.UI.ClanSizeFilterSetting
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: _JoinModeAdvanced
		Type: System.Boolean
		Offset in Defining Type: 0x2C4
		Has Default: False

	Field: _ServerListSorting
		Type: ProjectM.UI.ServerListSorting
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: _LatencyIndex
		Type: System.Int32
		Offset in Defining Type: 0x2CC
		Has Default: False

	Field: _Password
		Type: System.String
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: _SetPasswordFocus
		Type: System.Boolean
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: _LatencySettings
		Type: System.Collections.Generic.List`1<ProjectM.UI.PlayJoinMenuView/LatencySetting>
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: _Filter_ShowOnlyWithCharacter
		Type: System.Boolean
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: _Filter_ShowPasswordProtected
		Type: System.Boolean
		Offset in Defining Type: 0x2E9
		Has Default: False

	Field: _Filter_ShowEmpty
		Type: System.Boolean
		Offset in Defining Type: 0x2EA
		Has Default: False

	Field: _Filter_ShowFull
		Type: System.Boolean
		Offset in Defining Type: 0x2EB
		Has Default: False

	Field: _Filter_ShowDedicated
		Type: System.Boolean
		Offset in Defining Type: 0x2EC
		Has Default: False

	Field: _Filter_ShowStandardSettings
		Type: System.Boolean
		Offset in Defining Type: 0x2ED
		Has Default: False

	Field: PrioritySettings
		Type: ProjectM.UI.ServerListPrioritySettings
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: _SelectedEntry
		Type: System.Nullable`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x338
		Has Default: False

	Field: _ConnectCheckServers
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x3D8
		Has Default: False

	Field: _PreviousIsRefreshing
		Type: System.Boolean
		Offset in Defining Type: 0x3E0
		Has Default: False

	Field: _ServerRules
		Type: System.Collections.Generic.Dictionary`2<System.String,System.String>
		Offset in Defining Type: 0x3E8
		Has Default: False

	Field: _DescriptionSB
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0x3F0
		Has Default: False

	Field: _SettingsSB
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0x3F8
		Has Default: False

	Field: _BloodBoundEnabled
		Type: System.Nullable`1<System.Boolean>
		Offset in Defining Type: 0x400
		Has Default: False

	Field: _CastleHeartDamageMode
		Type: System.Nullable`1<ProjectM.CastleHeartDamageMode>
		Offset in Defining Type: 0x402
		Has Default: False

	Field: _BalanceSettings
		Type: System.Nullable`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x404
		Has Default: False

	Method: get_DiscoveyTime:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0277C4A0
		Ram Offset 0x18277d6a0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02777680
		Ram Offset 0x182778880
		Virtual Method Slot: 65535

	Method: InitFilters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02778C20
		Ram Offset 0x182779e20
		Virtual Method Slot: 65535

	Method: SetBool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A2E0
		Ram Offset 0x18277b4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filter
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: v
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: prefsKey
			Type: System.String
			Default Value: 
	Method: SetFilter_GameMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A330
		Ram Offset 0x18277b530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeTypeFilter
			Default Value: 
	Method: SetFilter_HardCore:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A360
		Ram Offset 0x18277b560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setting
			Type: ProjectM.UI.FilterSetting
			Default Value: 
	Method: SetServerListSorting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A400
		Ram Offset 0x18277b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setting
			Type: ProjectM.UI.ServerListSorting
			Default Value: 
	Method: SetClanSizeFilter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A300
		Ram Offset 0x18277b500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setting
			Type: ProjectM.UI.ClanSizeFilterSetting
			Default Value: 
	Method: SetFilter_Latency:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A390
		Ram Offset 0x18277b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A430
		Ram Offset 0x18277b630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.JoinMenuState
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A440
		Ram Offset 0x18277b640
		Virtual Method Slot: 65535

	Method: InitInitData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779070
		Ram Offset 0x18277a270
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779A00
		Ram Offset 0x18277ac00
		Virtual Method Slot: 65535

	Method: OnButtonClick_Back:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02778AA0
		Ram Offset 0x182779ca0
		Virtual Method Slot: 65535

	Method: OnButtonClick_DirectConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779550
		Ram Offset 0x18277a750
		Virtual Method Slot: 65535

	Method: OnButtonClick_Join:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779560
		Ram Offset 0x18277a760
		Virtual Method Slot: 65535

	Method: OpenPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A220
		Ram Offset 0x18277b420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: popup
			Type: ProjectM.UI.SimplePopupBase
			Default Value: 
	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 4

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02778AC0
		Ram Offset 0x182779cc0
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02778AA0
		Ram Offset 0x182779ca0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277B080
		Ram Offset 0x18277c280
		Virtual Method Slot: 65535

	Method: UpdateServerInfoView:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277AC60
		Ram Offset 0x18277be60
		Virtual Method Slot: 65535

	Method: GetServerRules:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027788F0
		Ram Offset 0x182779af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipAddressInt
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: queryPort
			Type: System.UInt16
			Default Value: 
	Method: OnRulesResponded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A0E0
		Ram Offset 0x18277b2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ruleKey
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: ruleValue
			Type: System.String
			Default Value: 
	Method: OnRulesFailedToRespond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779A30
		Ram Offset 0x18277ac30
		Virtual Method Slot: 65535

	Method: OnRulesRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02779A90
		Ram Offset 0x18277ac90
		Virtual Method Slot: 65535

	Method: UpdateConnectDiscovery:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A970
		Ram Offset 0x18277bb70
		Virtual Method Slot: 65535

	Method: UpdateState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277B040
		Ram Offset 0x18277c240
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0277BFD0
		Ram Offset 0x18277d1d0
		Virtual Method Slot: 65535

	Method: <Awake>b__99_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A540
		Ram Offset 0x18277b740
		Virtual Method Slot: 65535

	Method: <Awake>b__99_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A5D0
		Ram Offset 0x18277b7d0
		Virtual Method Slot: 65535

	Method: <Awake>b__99_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A5F0
		Ram Offset 0x18277b7f0
		Virtual Method Slot: 65535

	Method: <Awake>b__99_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A650
		Ram Offset 0x18277b850
		Virtual Method Slot: 65535

	Method: <Awake>b__99_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A6C0
		Ram Offset 0x18277b8c0
		Virtual Method Slot: 65535

	Method: <Awake>b__99_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A6D0
		Ram Offset 0x18277b8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.String
			Default Value: 
	Method: <Awake>b__99_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A730
		Ram Offset 0x18277b930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.String
			Default Value: 
	Method: <Awake>b__99_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A330
		Ram Offset 0x18277b530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: <Awake>b__99_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A360
		Ram Offset 0x18277b560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: <Awake>b__99_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A400
		Ram Offset 0x18277b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: <Awake>b__99_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A300
		Ram Offset 0x18277b500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: <InitFilters>b__100_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A790
		Ram Offset 0x18277b990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <InitFilters>b__100_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A7E0
		Ram Offset 0x18277b9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <InitFilters>b__100_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A830
		Ram Offset 0x18277ba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <InitFilters>b__100_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A880
		Ram Offset 0x18277ba80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <InitFilters>b__100_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A8D0
		Ram Offset 0x18277bad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <InitFilters>b__100_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277A920
		Ram Offset 0x18277bb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 