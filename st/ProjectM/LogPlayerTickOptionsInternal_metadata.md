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
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22F00
		Ram Offset 0x184c23b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22F80
		Ram Offset 0x184c23b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22E90
		Ram Offset 0x184c23a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_PlayerHealth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A485F0
		Ram Offset 0x181a491f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: set_PlayerMovementState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD09E0
		Ram Offset 0x180bd15e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerMovementState
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22DD0
		Ram Offset 0x184c239d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22D40
		Ram Offset 0x184c23940
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22CC0
		Ram Offset 0x184c238c0
		Virtual Method Slot: 5
