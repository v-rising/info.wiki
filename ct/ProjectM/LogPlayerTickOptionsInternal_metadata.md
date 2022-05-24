Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_PlayerPosition
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PlayerViewRotation
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_IsPlayerViewZoomed
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_PlayerHealth
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_PlayerMovementState
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerMovementState
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7B80
		Ram Offset 0x182ef8d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7C00
		Ram Offset 0x182ef8e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7B00
		Ram Offset 0x182ef8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_PlayerHealth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7B70
		Ram Offset 0x182ef8d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: set_PlayerMovementState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E48A10
		Ram Offset 0x180e49c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerMovementState
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7A40
		Ram Offset 0x182ef8c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF79B0
		Ram Offset 0x182ef8bb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7930
		Ram Offset 0x182ef8b30
		Virtual Method Slot: 5
