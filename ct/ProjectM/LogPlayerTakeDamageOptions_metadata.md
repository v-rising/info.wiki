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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_VictimPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_VictimPlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_VictimPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82E0
		Ram Offset 0x181dd94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: get_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D8EA50
		Ram Offset 0x180d8fc50
		Virtual Method Slot: 65535

	Method: set_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EF7A50
		Ram Offset 0x180ef8c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EB7390
		Ram Offset 0x180eb8590
		Virtual Method Slot: 65535

	Method: set_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA6960
		Ram Offset 0x180fa7b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FA6940
		Ram Offset 0x180fa7b40
		Virtual Method Slot: 65535

	Method: set_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FA6970
		Ram Offset 0x180fa7b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_HitBoneId_DEPRECATED:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C94700
		Ram Offset 0x180c95900
		Virtual Method Slot: 65535

	Method: set_HitBoneId_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94960
		Ram Offset 0x180c95b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DamageTaken:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DEF0
		Ram Offset 0x182b0f0f0
		Virtual Method Slot: 65535

	Method: set_DamageTaken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7640
		Ram Offset 0x182ef8840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_HealthRemaining:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E290
		Ram Offset 0x182b0f490
		Virtual Method Slot: 65535

	Method: set_HealthRemaining:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF76C0
		Ram Offset 0x182ef88c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DamageSource:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
		File Offset 0x00C76BB0
		Ram Offset 0x180c77db0
		Virtual Method Slot: 65535

	Method: set_DamageSource:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D899E0
		Ram Offset 0x180d8abe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
			Default Value: 
	Method: get_DamageType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
		File Offset 0x00C76BA0
		Ram Offset 0x180c77da0
		Virtual Method Slot: 65535

	Method: set_DamageType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF4A30
		Ram Offset 0x180ff5c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
			Default Value: 
	Method: get_DamageResult:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: set_DamageResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81FA0
		Ram Offset 0x180c831a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
			Default Value: 
	Method: get_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
	Method: get_TimeSincePlayerUseWeaponMs:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C82C30
		Ram Offset 0x180c83e30
		Virtual Method Slot: 65535

	Method: set_TimeSincePlayerUseWeaponMs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C70
		Ram Offset 0x180c83e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_DamagePosition:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_DamagePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C829F0
		Ram Offset 0x180c83bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
