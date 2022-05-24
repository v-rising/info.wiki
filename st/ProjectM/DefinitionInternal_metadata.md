Type: Epic.OnlineServices.Achievements.DefinitionInternal:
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

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Description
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

	Field: m_HiddenDescription
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_CompletionDescription
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_UnlockedIconId
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_LockedIconId
		Type: System.IntPtr
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_IsHidden
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_StatThresholdsCount
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: m_StatThresholds
		Type: System.IntPtr
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2110
		Ram Offset 0x1849c2d10
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2800
		Ram Offset 0x1849c3400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2260
		Ram Offset 0x1849c2e60
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2950
		Ram Offset 0x1849c3550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C21F0
		Ram Offset 0x1849c2df0
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C28E0
		Ram Offset 0x1849c34e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2520
		Ram Offset 0x1849c3120
		Virtual Method Slot: 65535

	Method: set_LockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2C00
		Ram Offset 0x1849c3800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C24B0
		Ram Offset 0x1849c30b0
		Virtual Method Slot: 65535

	Method: set_LockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2B90
		Ram Offset 0x1849c3790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_HiddenDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2360
		Ram Offset 0x1849c2f60
		Virtual Method Slot: 65535

	Method: set_HiddenDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2A40
		Ram Offset 0x1849c3640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CompletionDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2180
		Ram Offset 0x1849c2d80
		Virtual Method Slot: 65535

	Method: set_CompletionDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2870
		Ram Offset 0x1849c3470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedIconId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2790
		Ram Offset 0x1849c3390
		Virtual Method Slot: 65535

	Method: set_UnlockedIconId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2E60
		Ram Offset 0x1849c3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedIconId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049C2590
		Ram Offset 0x1849c3190
		Virtual Method Slot: 65535

	Method: set_LockedIconId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2C70
		Ram Offset 0x1849c3870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsHidden:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049C23D0
		Ram Offset 0x1849c2fd0
		Virtual Method Slot: 65535

	Method: set_IsHidden:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2AB0
		Ram Offset 0x1849c36b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_StatThresholds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.StatThresholds[]
		File Offset 0x049C2700
		Ram Offset 0x1849c3300
		Virtual Method Slot: 65535

	Method: set_StatThresholds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2DD0
		Ram Offset 0x1849c39d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.StatThresholds[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C1D30
		Ram Offset 0x1849c2930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.Definition
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C2080
		Ram Offset 0x1849c2c80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C19A0
		Ram Offset 0x1849c25a0
		Virtual Method Slot: 5
