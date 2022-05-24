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
		File Offset 0x02423170
		Ram Offset 0x182424370
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024235F0
		Ram Offset 0x1824247f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02423510
		Ram Offset 0x182424710
		Virtual Method Slot: 65535

	Method: set_UnlockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423990
		Ram Offset 0x182424b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024234A0
		Ram Offset 0x1824246a0
		Virtual Method Slot: 65535

	Method: set_UnlockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423920
		Ram Offset 0x182424b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02423330
		Ram Offset 0x182424530
		Virtual Method Slot: 65535

	Method: set_LockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024237B0
		Ram Offset 0x1824249b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024232C0
		Ram Offset 0x1824244c0
		Virtual Method Slot: 65535

	Method: set_LockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423740
		Ram Offset 0x182424940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_FlavorText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024231E0
		Ram Offset 0x1824243e0
		Virtual Method Slot: 65535

	Method: set_FlavorText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423660
		Ram Offset 0x182424860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedIconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02423580
		Ram Offset 0x182424780
		Virtual Method Slot: 65535

	Method: set_UnlockedIconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423A00
		Ram Offset 0x182424c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedIconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024233A0
		Ram Offset 0x1824245a0
		Virtual Method Slot: 65535

	Method: set_LockedIconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423820
		Ram Offset 0x182424a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsHidden:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02423250
		Ram Offset 0x182424450
		Virtual Method Slot: 65535

	Method: set_IsHidden:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024236D0
		Ram Offset 0x1824248d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_StatThresholds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.StatThresholds[]
		File Offset 0x02423410
		Ram Offset 0x182424610
		Virtual Method Slot: 65535

	Method: set_StatThresholds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02423890
		Ram Offset 0x182424a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.StatThresholds[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422DD0
		Ram Offset 0x182423fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.DefinitionV2
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024230E0
		Ram Offset 0x1824242e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422D10
		Ram Offset 0x182423f10
		Virtual Method Slot: 5
