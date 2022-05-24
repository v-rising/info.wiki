Type: Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptionsInternal:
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

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_TargetUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F06E0
		Ram Offset 0x1828f18e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F0670
		Ram Offset 0x1828f1870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F0590
		Ram Offset 0x1828f1790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F0500
		Ram Offset 0x1828f1700
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F0490
		Ram Offset 0x1828f1690
		Virtual Method Slot: 5
