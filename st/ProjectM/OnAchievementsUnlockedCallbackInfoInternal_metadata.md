Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal:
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

	Field: m_AchievementsCount
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AchievementIds
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04D20150
		Ram Offset 0x184d20d50
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04D201C0
		Ram Offset 0x184d20dc0
		Virtual Method Slot: 65535

	Method: get_AchievementIds:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x04D200B0
		Ram Offset 0x184d20cb0
		Virtual Method Slot: 65535
