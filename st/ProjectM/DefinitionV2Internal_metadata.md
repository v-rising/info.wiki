Type: Epic.OnlineServices.Achievements.DefinitionV2Internal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AchievementId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UnlockedDisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_UnlockedDescription
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_LockedDisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_LockedDescription
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_FlavorText
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_UnlockedIconURL
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_LockedIconURL
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_IsHidden
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_StatThresholdsCount
		Type: System.UInt32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: m_StatThresholds
		Type: System.IntPtr
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C3330
		Ram Offset 0x1849c3f30
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C37B0
		Ram Offset 0x1849c43b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C36D0
		Ram Offset 0x1849c42d0
		Virtual Method Slot: 65535

	Method: set_UnlockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3B50
		Ram Offset 0x1849c4750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C3660
		Ram Offset 0x1849c4260
		Virtual Method Slot: 65535

	Method: set_UnlockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3AE0
		Ram Offset 0x1849c46e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C34F0
		Ram Offset 0x1849c40f0
		Virtual Method Slot: 65535

	Method: set_LockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3970
		Ram Offset 0x1849c4570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C3480
		Ram Offset 0x1849c4080
		Virtual Method Slot: 65535

	Method: set_LockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3900
		Ram Offset 0x1849c4500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_FlavorText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C33A0
		Ram Offset 0x1849c3fa0
		Virtual Method Slot: 65535

	Method: set_FlavorText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3820
		Ram Offset 0x1849c4420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedIconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C3740
		Ram Offset 0x1849c4340
		Virtual Method Slot: 65535

	Method: set_UnlockedIconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3BC0
		Ram Offset 0x1849c47c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedIconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C3560
		Ram Offset 0x1849c4160
		Virtual Method Slot: 65535

	Method: set_LockedIconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C39E0
		Ram Offset 0x1849c45e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsHidden:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049C3410
		Ram Offset 0x1849c4010
		Virtual Method Slot: 65535

	Method: set_IsHidden:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3890
		Ram Offset 0x1849c4490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_StatThresholds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.StatThresholds[]
		File Offset 0x049C35D0
		Ram Offset 0x1849c41d0
		Virtual Method Slot: 65535

	Method: set_StatThresholds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C3A50
		Ram Offset 0x1849c4650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.StatThresholds[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2F90
		Ram Offset 0x1849c3b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.DefinitionV2
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C32A0
		Ram Offset 0x1849c3ea0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2ED0
		Ram Offset 0x1849c3ad0
		Virtual Method Slot: 5
