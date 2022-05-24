Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_EpicUserId_DEPRECATED
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_HiddenAchievementIds_DEPRECATED
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_HiddenAchievementsCount_DEPRECATED
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEFA60
		Ram Offset 0x184af0660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_EpicUserId_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEF960
		Ram Offset 0x184af0560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_HiddenAchievementIds_DEPRECATED:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEF9D0
		Ram Offset 0x184af05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEF870
		Ram Offset 0x184af0470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEF7E0
		Ram Offset 0x184af03e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEF760
		Ram Offset 0x184af0360
		Virtual Method Slot: 5
