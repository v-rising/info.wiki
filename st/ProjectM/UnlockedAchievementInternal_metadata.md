Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal:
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

	Field: m_UnlockTime
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0478E170
		Ram Offset 0x18478ed70
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478E270
		Ram Offset 0x18478ee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x0478E1E0
		Ram Offset 0x18478ede0
		Virtual Method Slot: 65535

	Method: set_UnlockTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478E2E0
		Ram Offset 0x18478eee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478E070
		Ram Offset 0x18478ec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.UnlockedAchievement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478DFE0
		Ram Offset 0x18478ebe0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478DF80
		Ram Offset 0x18478eb80
		Virtual Method Slot: 5
