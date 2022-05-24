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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_PlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_PlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_PlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_PlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7E240
		Ram Offset 0x180d7ee40
		Virtual Method Slot: 65535

	Method: set_IsPlayerViewZoomed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E270
		Ram Offset 0x180d7ee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0242E8D0
		Ram Offset 0x18242f4d0
		Virtual Method Slot: 65535

	Method: set_IsMeleeAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0242E080
		Ram Offset 0x18242ec80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WeaponName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_WeaponName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04C23910
		Ram Offset 0x184c24510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C23830
		Ram Offset 0x184c24430
		Virtual Method Slot: 4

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
