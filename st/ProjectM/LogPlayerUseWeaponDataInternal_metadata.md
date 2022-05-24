Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_PlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PlayerPosition
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_PlayerViewRotation
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_IsPlayerViewZoomed
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_IsMeleeAttack
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_WeaponName
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_PlayerHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 65535

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_PlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x04C23470
		Ram Offset 0x184c24070
		Virtual Method Slot: 65535

	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C236C0
		Ram Offset 0x184c242c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_PlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x04C234F0
		Ram Offset 0x184c240f0
		Virtual Method Slot: 65535

	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C23740
		Ram Offset 0x184c24340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04C23400
		Ram Offset 0x184c24000
		Virtual Method Slot: 65535

	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C23650
		Ram Offset 0x184c24250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04C23390
		Ram Offset 0x184c23f90
		Virtual Method Slot: 65535

	Method: set_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C235E0
		Ram Offset 0x184c241e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WeaponName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04C23570
		Ram Offset 0x184c24170
		Virtual Method Slot: 65535

	Method: set_WeaponName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C237C0
		Ram Offset 0x184c243c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C23240
		Ram Offset 0x184c23e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C231B0
		Ram Offset 0x184c23db0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C23130
		Ram Offset 0x184c23d30
		Virtual Method Slot: 5
