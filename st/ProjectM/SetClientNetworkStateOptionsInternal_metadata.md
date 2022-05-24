Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal:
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

	Field: m_IsNetworkActive
		Type: System.Int32
		Offset in Defining Type: 0x10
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
	Method: set_IsNetworkActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4400
		Ram Offset 0x1848d5000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4380
		Ram Offset 0x1848d4f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D42F0
		Ram Offset 0x1848d4ef0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4290
		Ram Offset 0x1848d4e90
		Virtual Method Slot: 5
