Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <PlayerHandle>k__BackingField
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <PlayerPosition>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <PlayerViewRotation>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Quat
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <IsPlayerViewZoomed>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <IsMeleeAttack>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: <WeaponName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_PlayerHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_PlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_PlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CF9AC0
		Ram Offset 0x180cfacc0
		Virtual Method Slot: 65535

	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF7F60
		Ram Offset 0x180ff9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EF88C0
		Ram Offset 0x182ef9ac0
		Virtual Method Slot: 65535

	Method: set_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF88D0
		Ram Offset 0x182ef9ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WeaponName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_WeaponName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02EF85A0
		Ram Offset 0x182ef97a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF84C0
		Ram Offset 0x182ef96c0
		Virtual Method Slot: 4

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
