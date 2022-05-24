Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopyleaderboarddefinitionbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryleaderboarduserscoresApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryleaderboardranksApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryleaderboarddefinitionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: LeaderboarduserscoreApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LeaderboardrecordApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: GetleaderboarduserscorecountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TimeUndefined
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -1

	Static Field: GetleaderboardrecordcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DefinitionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyleaderboarduserscorebyuseridApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyleaderboarduserscorebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyleaderboardrecordbyuseridApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CopyleaderboardrecordbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CopyleaderboarddefinitionbyleaderboardidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetleaderboarddefinitioncountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UserscoresquerystatinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyLeaderboardDefinitionByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441080
		Ram Offset 0x182442280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardDefinition
			Type: Epic.OnlineServices.Leaderboards.Definition
			Default Value: 
	Method: CopyLeaderboardDefinitionByLeaderboardId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441180
		Ram Offset 0x182442380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByLeaderboardIdOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardDefinition
			Type: Epic.OnlineServices.Leaderboards.Definition
			Default Value: 
	Method: CopyLeaderboardRecordByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441280
		Ram Offset 0x182442480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardRecord
			Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
			Default Value: 
	Method: CopyLeaderboardRecordByUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441380
		Ram Offset 0x182442580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByUserIdOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardRecord
			Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
			Default Value: 
	Method: CopyLeaderboardUserScoreByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441480
		Ram Offset 0x182442680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardUserScore
			Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
			Default Value: 
	Method: CopyLeaderboardUserScoreByUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02441580
		Ram Offset 0x182442780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptions
			Default Value: 
		Parameter 1:
			Name: outLeaderboardUserScore
			Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
			Default Value: 
	Method: GetLeaderboardDefinitionCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02441680
		Ram Offset 0x182442880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.GetLeaderboardDefinitionCountOptions
			Default Value: 
	Method: GetLeaderboardRecordCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02441730
		Ram Offset 0x182442930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.GetLeaderboardRecordCountOptions
			Default Value: 
	Method: GetLeaderboardUserScoreCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x024417E0
		Ram Offset 0x1824429e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.GetLeaderboardUserScoreCountOptions
			Default Value: 
	Method: QueryLeaderboardDefinitions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02441A70
		Ram Offset 0x182442c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
			Default Value: 
	Method: QueryLeaderboardRanks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02441BB0
		Ram Offset 0x182442db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardRanksOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallback
			Default Value: 
	Method: QueryLeaderboardUserScores:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02441CF0
		Ram Offset 0x182442ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallback
			Default Value: 
	Method: OnQueryLeaderboardDefinitionsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02441890
		Ram Offset 0x182442a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryLeaderboardRanksCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02441930
		Ram Offset 0x182442b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryLeaderboardUserScoresCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x024419D0
		Ram Offset 0x182442bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 