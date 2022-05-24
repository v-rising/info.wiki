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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_ClientHandle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_ClientAuthStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_ClientAuthStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientAuthStatus
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04D21770
		Ram Offset 0x184d22370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D215B0
		Ram Offset 0x184d221b0
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
