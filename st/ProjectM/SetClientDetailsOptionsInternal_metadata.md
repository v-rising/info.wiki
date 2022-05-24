Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ClientFlags
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientFlags
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ClientInputMethod
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientInput
		Offset in Defining Type: 0x14
		Has Default: False

	Method: set_ClientHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ClientFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientFlags
			Default Value: 
	Method: set_ClientInputMethod:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientInput
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4270
		Ram Offset 0x1848d4e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D41D0
		Ram Offset 0x1848d4dd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4170
		Ram Offset 0x1848d4d70
		Virtual Method Slot: 5
