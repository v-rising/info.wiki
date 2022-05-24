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
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_VictimPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7830
		Ram Offset 0x182ef8a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_VictimPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF78B0
		Ram Offset 0x182ef8ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_AttackerPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_AttackerPlayerPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF74C0
		Ram Offset 0x182ef86c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: set_AttackerPlayerViewRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7540
		Ram Offset 0x182ef8740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: set_IsHitscanAttack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7740
		Ram Offset 0x182ef8940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_HasLineOfSight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7650
		Ram Offset 0x182ef8850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_IsCriticalHit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF76D0
		Ram Offset 0x182ef88d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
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
	Method: set_PlayerUseWeaponData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF77B0
		Ram Offset 0x182ef89b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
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
	Method: set_DamagePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF75C0
		Ram Offset 0x182ef87c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7300
		Ram Offset 0x182ef8500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7270
		Ram Offset 0x182ef8470
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF71C0
		Ram Offset 0x182ef83c0
		Virtual Method Slot: 5
