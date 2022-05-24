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
		File Offset 0x02421F50
		Ram Offset 0x182423150
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422640
		Ram Offset 0x182423840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024220A0
		Ram Offset 0x1824232a0
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422790
		Ram Offset 0x182423990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02422030
		Ram Offset 0x182423230
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422720
		Ram Offset 0x182423920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02422360
		Ram Offset 0x182423560
		Virtual Method Slot: 65535

	Method: set_LockedDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422A40
		Ram Offset 0x182423c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024222F0
		Ram Offset 0x1824234f0
		Virtual Method Slot: 65535

	Method: set_LockedDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024229D0
		Ram Offset 0x182423bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_HiddenDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024221A0
		Ram Offset 0x1824233a0
		Virtual Method Slot: 65535

	Method: set_HiddenDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422880
		Ram Offset 0x182423a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CompletionDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02421FC0
		Ram Offset 0x1824231c0
		Virtual Method Slot: 65535

	Method: set_CompletionDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024226B0
		Ram Offset 0x1824238b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockedIconId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024225D0
		Ram Offset 0x1824237d0
		Virtual Method Slot: 65535

	Method: set_UnlockedIconId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422CA0
		Ram Offset 0x182423ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LockedIconId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x024223D0
		Ram Offset 0x1824235d0
		Virtual Method Slot: 65535

	Method: set_LockedIconId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422AB0
		Ram Offset 0x182423cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsHidden:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02422210
		Ram Offset 0x182423410
		Virtual Method Slot: 65535

	Method: set_IsHidden:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024228F0
		Ram Offset 0x182423af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_StatThresholds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.StatThresholds[]
		File Offset 0x02422540
		Ram Offset 0x182423740
		Virtual Method Slot: 65535

	Method: set_StatThresholds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02422C10
		Ram Offset 0x182423e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.StatThresholds[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02421B70
		Ram Offset 0x182422d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.Definition
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02421EC0
		Ram Offset 0x1824230c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024217E0
		Ram Offset 0x1824229e0
		Virtual Method Slot: 5
