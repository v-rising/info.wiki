Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptionsInternal:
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

	Field: m_StatName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A21CE0
		Ram Offset 0x184a228e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_StatName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A21C70
		Ram Offset 0x184a22870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A21B90
		Ram Offset 0x184a22790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A21B00
		Ram Offset 0x184a22700
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A21A90
		Ram Offset 0x184a22690
		Virtual Method Slot: 5
