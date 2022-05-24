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
		File Offset 0x04A25450
		Ram Offset 0x184a26050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A253E0
		Ram Offset 0x184a25fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A25270
		Ram Offset 0x184a25e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A25350
		Ram Offset 0x184a25f50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A25200
		Ram Offset 0x184a25e00
		Virtual Method Slot: 5
