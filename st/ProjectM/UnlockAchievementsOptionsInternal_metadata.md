Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal:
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

	Field: m_AchievementIds
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AchievementsCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B400
		Ram Offset 0x18478c000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AchievementIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B370
		Ram Offset 0x18478bf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B240
		Ram Offset 0x18478be40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B2E0
		Ram Offset 0x18478bee0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B1D0
		Ram Offset 0x18478bdd0
		Virtual Method Slot: 5
