Type: Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ClientHandle>k__BackingField
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ClientAuthStatus>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_ClientHandle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_ClientAuthStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_ClientAuthStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03654950
		Ram Offset 0x183655b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03654790
		Ram Offset 0x183655990
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
