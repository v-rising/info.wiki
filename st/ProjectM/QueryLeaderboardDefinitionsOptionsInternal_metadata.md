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
		File Offset 0x04AF5140
		Ram Offset 0x184af5d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF5050
		Ram Offset 0x184af5c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF50D0
		Ram Offset 0x184af5cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF4EE0
		Ram Offset 0x184af5ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF4E50
		Ram Offset 0x184af5a50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF4DF0
		Ram Offset 0x184af59f0
		Virtual Method Slot: 5
