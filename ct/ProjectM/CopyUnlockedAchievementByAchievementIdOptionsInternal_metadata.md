Type: Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_AchievementId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024871B0
		Ram Offset 0x1824883b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02487140
		Ram Offset 0x182488340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02486FD0
		Ram Offset 0x1824881d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024870B0
		Ram Offset 0x1824882b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02486F60
		Ram Offset 0x182488160
		Virtual Method Slot: 5
