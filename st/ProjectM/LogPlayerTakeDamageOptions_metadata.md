Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <VictimPlayerHandle>k__BackingField
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <VictimPlayerPosition>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <VictimPlayerViewRotation>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Quat
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AttackerPlayerHandle>k__BackingField
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <AttackerPlayerPosition>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <AttackerPlayerViewRotation>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Quat
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <IsHitscanAttack>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <HasLineOfSight>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Field: <IsCriticalHit>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x42
		Has Default: False

	Field: <HitBoneId_DEPRECATED>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: <DamageTaken>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <HealthRemaining>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: <DamageSource>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <DamageType>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: <DamageResult>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <PlayerUseWeaponData>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <TimeSincePlayerUseWeaponMs>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <DamagePosition>k__BackingField
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_VictimPlayerHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_VictimPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_VictimPlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_VictimPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BBB0
		Ram Offset 0x18479c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F8E2F0
		Ram Offset 0x180f8eef0
		Virtual Method Slot: 65535

	Method: set_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E9C750
		Ram Offset 0x181e9d350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02555150
		Ram Offset 0x182555d50
		Virtual Method Slot: 65535

	Method: set_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02819710
		Ram Offset 0x18281a310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028196F0
		Ram Offset 0x18281a2f0
		Virtual Method Slot: 65535

	Method: set_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02819720
		Ram Offset 0x18281a320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_HitBoneId_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01A00E60
		Ram Offset 0x181a01a60
		Virtual Method Slot: 65535

	Method: set_HitBoneId_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A010A0
		Ram Offset 0x181a01ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DamageTaken:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCE10
		Ram Offset 0x1811dda10
		Virtual Method Slot: 65535

	Method: set_DamageTaken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386EE10
		Ram Offset 0x18386fa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_HealthRemaining:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DD1D0
		Ram Offset 0x1811dddd0
		Virtual Method Slot: 65535

	Method: set_HealthRemaining:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BF100
		Ram Offset 0x1818bfd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DamageSource:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
		File Offset 0x007C9600
		Ram Offset 0x1807ca200
		Virtual Method Slot: 65535

	Method: set_DamageSource:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01132A60
		Ram Offset 0x181133660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
			Default Value: 
	Method: get_DamageType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
		File Offset 0x007C9640
		Ram Offset 0x1807ca240
		Virtual Method Slot: 65535

	Method: set_DamageType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02206C30
		Ram Offset 0x182207830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
			Default Value: 
	Method: get_DamageResult:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: set_DamageResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0F090
		Ram Offset 0x180e0fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
			Default Value: 
	Method: get_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
	Method: get_TimeSincePlayerUseWeaponMs:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

	Method: set_TimeSincePlayerUseWeaponMs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019EF5C0
		Ram Offset 0x1819f01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DamagePosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_DamagePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
