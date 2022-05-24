Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_StatName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Aggregation
		Type: Epic.OnlineServices.Leaderboards.LeaderboardAggregation
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_StatName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A89760
		Ram Offset 0x184a8a360
		Virtual Method Slot: 65535

	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A897D0
		Ram Offset 0x184a8a3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Aggregation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.LeaderboardAggregation
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_Aggregation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.LeaderboardAggregation
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A896C0
		Ram Offset 0x184a8a2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A89630
		Ram Offset 0x184a8a230
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A895D0
		Ram Offset 0x184a8a1d0
		Virtual Method Slot: 5
