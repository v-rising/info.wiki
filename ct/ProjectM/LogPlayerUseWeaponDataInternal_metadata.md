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
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 65535

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_PlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x02EF8100
		Ram Offset 0x182ef9300
		Virtual Method Slot: 65535

	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF8350
		Ram Offset 0x182ef9550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_PlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x02EF8180
		Ram Offset 0x182ef9380
		Virtual Method Slot: 65535

	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF83D0
		Ram Offset 0x182ef95d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EF8090
		Ram Offset 0x182ef9290
		Virtual Method Slot: 65535

	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF82E0
		Ram Offset 0x182ef94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EF8020
		Ram Offset 0x182ef9220
		Virtual Method Slot: 65535

	Method: set_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF8270
		Ram Offset 0x182ef9470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WeaponName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02EF8200
		Ram Offset 0x182ef9400
		Virtual Method Slot: 65535

	Method: set_WeaponName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF8450
		Ram Offset 0x182ef9650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7ED0
		Ram Offset 0x182ef90d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7E40
		Ram Offset 0x182ef9040
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7DC0
		Ram Offset 0x182ef8fc0
		Virtual Method Slot: 5
