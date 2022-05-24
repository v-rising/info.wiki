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
		File Offset 0x04AF5940
		Ram Offset 0x184af6540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF58B0
		Ram Offset 0x184af64b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
			Default Value: 
	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF5830
		Ram Offset 0x184af6430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF5740
		Ram Offset 0x184af6340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF57C0
		Ram Offset 0x184af63c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF55B0
		Ram Offset 0x184af61b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF5520
		Ram Offset 0x184af6120
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF54A0
		Ram Offset 0x184af60a0
		Virtual Method Slot: 5
