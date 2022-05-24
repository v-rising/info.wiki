Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal:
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

	Field: m_Rank
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Score
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_UserDisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x024405D0
		Ram Offset 0x1824417d0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024406C0
		Ram Offset 0x1824418c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Rank:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_Rank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Score:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: set_Score:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_UserDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02440560
		Ram Offset 0x182441760
		Virtual Method Slot: 65535

	Method: set_UserDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440650
		Ram Offset 0x182441850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024403E0
		Ram Offset 0x1824415e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024404D0
		Ram Offset 0x1824416d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02440370
		Ram Offset 0x182441570
		Virtual Method Slot: 5
