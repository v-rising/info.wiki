Type: ProjectM.UI.PlayContinueMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.PlayContinueMenuView/<>c
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_1
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_2

	Field: MainStateBackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HostButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: JoinButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RefreshButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AutoRefreshImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ServerInfoContainer
		Type: ProjectM.ServerInfoContainer
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ServerSettingsPopup
		Type: ProjectM.UI.Popup_ServerSettingDetails
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ActivePopup
		Type: ProjectM.UI.SimplePopupBase
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _DiscoveryClient
		Type: ProjectM.Network.DiscoveryClient
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _DiscoveryStartTime
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ConnectDiscoveryServer
		Type: System.Nullable`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _CachedServerListEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CachedContinueServerListEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ServerListEntries
		Type: StunShared.UI.UI_Cache`1<NewServerListEntryComponent>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ServerListEntryPrefab
		Type: NewServerListEntryComponent
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ServerListEntriesParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ServerListRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SaveListEntries
		Type: StunShared.UI.UI_Cache`1<NewSaveListEntryComponent>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: SaveListEntryPrefab
		Type: NewSaveListEntryComponent
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: SaveListEntriesParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: SaveListRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _SelectedSession
		Type: System.String
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _SelectedSaveIndex
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SelectedServerEntry
		Type: System.Nullable`1<ProjectM.UI.ServerListEntryUIData>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _SelectedSaveEntry
		Type: System.Nullable`1<SaveListEntryData>
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _ConnectCheckServers
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: _ServerHistory
		Type: ProjectM.Shared.ServerHistory
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: _Saves
		Type: System.Collections.Generic.List`1<ProjectM.SaveFileData>
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: _Password
		Type: System.String
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: _SetPasswordFocus
		Type: System.Boolean
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: ScrollRectTest
		Type: StunScrollRect
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: _ServerRules
		Type: System.Collections.Generic.Dictionary`2<System.String,System.String>
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: _DescriptionSB
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _SettingsSB
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: _BloodBoundEnabled
		Type: System.Nullable`1<System.Boolean>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _CastleHeartDamageMode
		Type: System.Nullable`1<ProjectM.CastleHeartDamageMode>
		Offset in Defining Type: 0x1F2
		Has Default: False

	Field: _BalanceSettings
		Type: System.Nullable`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x1F4
		Has Default: False

	Method: get_DiscoveyTime:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01E121D0
		Ram Offset 0x181e133d0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0DD60
		Ram Offset 0x181e0ef60
		Virtual Method Slot: 65535

	Method: OpenPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0F690
		Ram Offset 0x181e10890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: popup
			Type: ProjectM.UI.SimplePopupBase
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0F750
		Ram Offset 0x181e10950
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A5F2F0
		Ram Offset 0x181a604f0
		Virtual Method Slot: 65535

	Method: OnButtonClick_Back:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: OnButtonClick_Join:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0E9F0
		Ram Offset 0x181e0fbf0
		Virtual Method Slot: 65535

	Method: OnButtonClick_Host:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0E5D0
		Ram Offset 0x181e0f7d0
		Virtual Method Slot: 65535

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
		File Offset 0x01E0E490
		Ram Offset 0x181e0f690
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E10D60
		Ram Offset 0x181e11f60
		Virtual Method Slot: 65535

	Method: UpdateServerInfoView:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E10720
		Ram Offset 0x181e11920
		Virtual Method Slot: 65535

	Method: GetServerRules:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0E2E0
		Ram Offset 0x181e0f4e0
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
		File Offset 0x01E0F550
		Ram Offset 0x181e10750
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
		File Offset 0x01E0EEA0
		Ram Offset 0x181e100a0
		Virtual Method Slot: 65535

	Method: OnRulesRefreshComplete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0EF00
		Ram Offset 0x181e10100
		Virtual Method Slot: 65535

	Method: UpdateConnectDiscovery:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E103F0
		Ram Offset 0x181e115f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E12050
		Ram Offset 0x181e13250
		Virtual Method Slot: 65535

	Method: <Awake>b__34_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0FD50
		Ram Offset 0x181e10f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.String
			Default Value: 
	Method: <Awake>b__34_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0FF50
		Ram Offset 0x181e11150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.String
			Default Value: 
	Method: <Awake>b__34_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0FFE0
		Ram Offset 0x181e111e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.String
			Default Value: 
	Method: <Awake>b__34_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E10160
		Ram Offset 0x181e11360
		Virtual Method Slot: 65535

	Method: <Awake>b__34_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E10220
		Ram Offset 0x181e11420
		Virtual Method Slot: 65535
