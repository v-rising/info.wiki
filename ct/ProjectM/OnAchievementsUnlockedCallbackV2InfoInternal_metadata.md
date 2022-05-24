Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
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

	Field: m_UnlockTime
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x03653830
		Ram Offset 0x183654a30
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x03653930
		Ram Offset 0x183654b30
		Virtual Method Slot: 65535

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036537C0
		Ram Offset 0x1836549c0
		Virtual Method Slot: 65535

	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x036538A0
		Ram Offset 0x183654aa0
		Virtual Method Slot: 65535
