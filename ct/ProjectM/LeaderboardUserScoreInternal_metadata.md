Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Score
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02440CD0
		Ram Offset 0x182441ed0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440D50
		Ram Offset 0x182441f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Score:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_Score:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440C30
		Ram Offset 0x182441e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440BA0
		Ram Offset 0x182441da0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440B40
		Ram Offset 0x182441d40
		Virtual Method Slot: 5
