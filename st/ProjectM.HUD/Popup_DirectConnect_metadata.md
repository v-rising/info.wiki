Type: ProjectM.UI.Popup_DirectConnect:
	Base Class: 
		ProjectM.UI.SimplePopupBase

	Interfaces:

	Nested Types:
		ProjectM.UI.Popup_DirectConnect/TryConnectError

	Static Field: STEAM_ID_MASK
		Type: System.UInt64
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 90071992547409920

	Field: ServerInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PasswordInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CheckButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConnectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LoadSpinner
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Progressbar
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ServerInfoNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ServerName
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ServerUsers
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ServerDay
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ServerVersion
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x78
		Has Default: False

	Field: OKColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ServerFoundSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ServerNotFoundSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: MessageText
		Type: LocalizedText
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LC_ServerCheckTimeout
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LC_Players
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LC_Day
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LC_GameVersion
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _DiscoveryClient
		Type: ProjectM.Network.DiscoveryClient
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _Servers
		Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _DiscoveryServerInfo
		Type: System.Nullable`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _DiscoveryStartTime
		Type: System.Single
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _DiscoveryResponseTime
		Type: System.Single
		Offset in Defining Type: 0x124
		Has Default: False

	Field: _ValidInput
		Type: System.Boolean
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _FoundServer
		Type: ProjectM.Network.ServerDiscoveryData
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _GameVersion
		Type: System.Int32
		Offset in Defining Type: 0x948
		Has Default: False

	Field: _ConnectServerInfo
		Type: System.Nullable`1<ProjectM.Network.ServerInfo>
		Offset in Defining Type: 0x950
		Has Default: False

	Method: get_DiscoveyTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00F83AB0
		Ram Offset 0x180f846b0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F810B0
		Ram Offset 0x180f81cb0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82F10
		Ram Offset 0x180f83b10
		Virtual Method Slot: 65535

	Method: OnShow:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F82870
		Ram Offset 0x180f83470
		Virtual Method Slot: 6

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83790
		Ram Offset 0x180f84390
		Virtual Method Slot: 65535

	Method: HandleDiscoveryInProgress:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F814C0
		Ram Offset 0x180f820c0
		Virtual Method Slot: 65535

	Method: TryConnectToServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F83270
		Ram Offset 0x180f83e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
		Parameter 1:
			Name: status
			Type: ProjectM.UI.Popup_DirectConnect/TryConnectError
			Default Value: 
	Method: OnValueChange_ServerInputField:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82980
		Ram Offset 0x180f83580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: val
			Type: System.String
			Default Value: 
	Method: FocusInputField:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F81480
		Ram Offset 0x180f82080
		Virtual Method Slot: 65535

	Method: HasValidServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F82420
		Ram Offset 0x180f83020
		Virtual Method Slot: 65535

	Method: HasServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F82410
		Ram Offset 0x180f83010
		Virtual Method Slot: 65535

	Method: CheckInput:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F81280
		Ram Offset 0x180f81e80
		Virtual Method Slot: 65535

	Method: TryGetPlatformId:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F834F0
		Ram Offset 0x180f840f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: TryGetServerAddressAndPort:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F83570
		Ram Offset 0x180f84170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: host
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: port
			Type: System.Int32
			Default Value: 
	Method: OnButtonClick_Check:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82460
		Ram Offset 0x180f83060
		Virtual Method Slot: 65535

	Method: OnButtonClick_Cancel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82440
		Ram Offset 0x180f83040
		Virtual Method Slot: 65535

	Method: OnButtonClick_Connect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82470
		Ram Offset 0x180f83070
		Virtual Method Slot: 65535

	Method: TryConnectToServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F83170
		Ram Offset 0x180f83d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: status
			Type: ProjectM.UI.Popup_DirectConnect/TryConnectError
			Default Value: 
	Method: TryConnectToServerIpv4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F83000
		Ram Offset 0x180f83c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: address
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: status
			Type: ProjectM.UI.Popup_DirectConnect/TryConnectError
			Default Value: 
	Method: OnButtonClick_Connect_old:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F826F0
		Ram Offset 0x180f832f0
		Virtual Method Slot: 65535

	Method: SendDiscovery:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F829C0
		Ram Offset 0x180f835c0
		Virtual Method Slot: 65535

	Method: ClearMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F81340
		Ram Offset 0x180f81f40
		Virtual Method Slot: 65535

	Method: SetMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82BA0
		Ram Offset 0x180f837a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ClearServerInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F813B0
		Ram Offset 0x180f81fb0
		Virtual Method Slot: 65535

	Method: SetServerInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82C20
		Ram Offset 0x180f83820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverData
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F823D0
		Ram Offset 0x180f82fd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
