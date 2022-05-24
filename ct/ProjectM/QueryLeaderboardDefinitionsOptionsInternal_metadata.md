Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_StartTime
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_EndTime
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EDAD0
		Ram Offset 0x1828eecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED9E0
		Ram Offset 0x1828eebe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EDA60
		Ram Offset 0x1828eec60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED870
		Ram Offset 0x1828eea70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED7E0
		Ram Offset 0x1828ee9e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED780
		Ram Offset 0x1828ee980
		Virtual Method Slot: 5
