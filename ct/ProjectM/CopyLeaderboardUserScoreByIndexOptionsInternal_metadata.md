Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LeaderboardUserScoreIndex
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_StatName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_LeaderboardUserScoreIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02483780
		Ram Offset 0x182484980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02483670
		Ram Offset 0x182484870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024836F0
		Ram Offset 0x1824848f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02483610
		Ram Offset 0x182484810
		Virtual Method Slot: 5
