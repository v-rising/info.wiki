Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <UserIds>k__BackingField
		Type: Epic.OnlineServices.ProductUserId[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <StatInfo>k__BackingField
		Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <StartTime>k__BackingField
		Type: System.Nullable`1<System.DateTimeOffset>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <EndTime>k__BackingField
		Type: System.Nullable`1<System.DateTimeOffset>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_UserIds:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_UserIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: get_StatInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
			Default Value: 
	Method: get_StartTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x025B0920
		Ram Offset 0x1825b1b20
		Virtual Method Slot: 65535

	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0950
		Ram Offset 0x1825b1b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_EndTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x028EE360
		Ram Offset 0x1828ef560
		Virtual Method Slot: 65535

	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EE380
		Ram Offset 0x1828ef580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81F90
		Ram Offset 0x180c83190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
