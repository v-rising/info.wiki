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
		File Offset 0x049E0750
		Ram Offset 0x1849e1350
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E0840
		Ram Offset 0x1849e1440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Rank:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_Rank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Score:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535

	Method: set_Score:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_UserDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049E06E0
		Ram Offset 0x1849e12e0
		Virtual Method Slot: 65535

	Method: set_UserDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E07D0
		Ram Offset 0x1849e13d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E0560
		Ram Offset 0x1849e1160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E0650
		Ram Offset 0x1849e1250
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E04F0
		Ram Offset 0x1849e10f0
		Virtual Method Slot: 5
