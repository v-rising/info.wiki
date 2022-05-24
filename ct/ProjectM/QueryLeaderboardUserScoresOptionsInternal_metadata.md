Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UserIds
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UserIdsCount
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_StatInfo
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_StatInfoCount
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_StartTime
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_EndTime
		Type: System.Int64
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Method: set_UserIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE2D0
		Ram Offset 0x1828ef4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE240
		Ram Offset 0x1828ef440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
			Default Value: 
	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE1C0
		Ram Offset 0x1828ef3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE0D0
		Ram Offset 0x1828ef2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE150
		Ram Offset 0x1828ef350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EDF40
		Ram Offset 0x1828ef140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EDEB0
		Ram Offset 0x1828ef0b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EDE30
		Ram Offset 0x1828ef030
		Virtual Method Slot: 5
