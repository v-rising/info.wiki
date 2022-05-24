Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <UserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Rank>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Score>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <UserDisplayName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Rank:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_Rank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Score:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535

	Method: set_Score:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF6BE0
		Ram Offset 0x180ff7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_UserDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_UserDisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02440730
		Ram Offset 0x182441930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024408E0
		Ram Offset 0x182441ae0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
