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
		File Offset 0x026DA7C0
		Ram Offset 0x1826db9c0
		Virtual Method Slot: 65535

	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA830
		Ram Offset 0x1826dba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Aggregation:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.LeaderboardAggregation
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_Aggregation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.LeaderboardAggregation
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA720
		Ram Offset 0x1826db920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA690
		Ram Offset 0x1826db890
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DA630
		Ram Offset 0x1826db830
		Virtual Method Slot: 5
