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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_UserIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: get_StatInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[]
			Default Value: 
	Method: get_StartTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x01E927B0
		Ram Offset 0x181e933b0
		Virtual Method Slot: 65535

	Method: set_StartTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A57D30
		Ram Offset 0x184a58930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_EndTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x04AF59D0
		Ram Offset 0x184af65d0
		Virtual Method Slot: 65535

	Method: set_EndTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AF59F0
		Ram Offset 0x184af65f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
