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
		File Offset 0x01DC7200
		Ram Offset 0x181dc8400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_AchievementIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC7170
		Ram Offset 0x181dc8370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC7040
		Ram Offset 0x181dc8240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC70E0
		Ram Offset 0x181dc82e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC6FD0
		Ram Offset 0x181dc81d0
		Virtual Method Slot: 5
