Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_AchievementId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02485130
		Ram Offset 0x182486330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02485050
		Ram Offset 0x182486250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024850C0
		Ram Offset 0x1824862c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02484E90
		Ram Offset 0x182486090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02484FC0
		Ram Offset 0x1824861c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02484E10
		Ram Offset 0x182486010
		Virtual Method Slot: 5
