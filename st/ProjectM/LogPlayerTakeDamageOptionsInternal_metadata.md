Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_VictimPlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_VictimPlayerPosition
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_VictimPlayerViewRotation
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AttackerPlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_AttackerPlayerPosition
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_AttackerPlayerViewRotation
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_IsHitscanAttack
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_HasLineOfSight
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: m_IsCriticalHit
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_HitBoneId_DEPRECATED
		Type: System.UInt32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: m_DamageTaken
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_HealthRemaining
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: m_DamageSource
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_DamageType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: m_DamageResult
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_PlayerUseWeaponData
		Type: System.IntPtr
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_TimeSincePlayerUseWeaponMs
		Type: System.UInt32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_DamagePosition
		Type: System.IntPtr
		Offset in Defining Type: 0x70
		Has Default: False

	Method: set_VictimPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_VictimPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22BC0
		Ram Offset 0x184c237c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22C40
		Ram Offset 0x184c23840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0195F720
		Ram Offset 0x181960320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22870
		Ram Offset 0x184c23470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C228F0
		Ram Offset 0x184c234f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22AD0
		Ram Offset 0x184c236d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C229F0
		Ram Offset 0x184c235f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22A60
		Ram Offset 0x184c23660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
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
	Method: set_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22B40
		Ram Offset 0x184c23740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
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
	Method: set_DamagePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22970
		Ram Offset 0x184c23570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C226B0
		Ram Offset 0x184c232b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22620
		Ram Offset 0x184c23220
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22570
		Ram Offset 0x184c23170
		Virtual Method Slot: 5
