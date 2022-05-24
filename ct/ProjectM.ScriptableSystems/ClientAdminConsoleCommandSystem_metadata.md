Type: ProjectM.ClientAdminConsoleCommandSystem:
	Base Class: 
		ProjectM.ConsoleCommandSystem

	Interfaces:

	Nested Types:
		ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass2_0
		ProjectM.ClientAdminConsoleCommandSystem/<>c
		ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass7_0
		ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass9_0
		ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass11_0
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_SuggestCharacterNames_LambdaJob0
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__2_0_LambdaJob0

	Field: _SyncedServerDebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Allowed_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Allowed_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>SuggestCharacterNames_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>SuggestCharacterNames_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>AuthUser_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>AuthUser_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__2_0_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <><OnCreateConsoleCommands>b__2_0_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Initialize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025FE0D0
		Ram Offset 0x1825ff2d0
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025FE270
		Ram Offset 0x1825ff470
		Virtual Method Slot: 14

	Method: DebugViewEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FDD40
		Ram Offset 0x1825fef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ToggleDebugViewMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FFFD0
		Ram Offset 0x1826011d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryString
			Type: System.String
			Default Value: 
	Method: InitializeDebugViewModeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FDDD0
		Ram Offset 0x1825fefd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultConsoleCommand
			Type: Engine.Console.DefaultConsoleCommand
			Default Value: 
	Method: Observe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FE220
		Ram Offset 0x1825ff420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: System.Int32
			Default Value: 
	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x025FD660
		Ram Offset 0x1825fe860
		Virtual Method Slot: 17

	Method: TryFindUserWithName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02600180
		Ram Offset 0x182601380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Network.User
			Default Value: 
	Method: SuggestCharacterNames:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FFE50
		Ram Offset 0x182601050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestionCollection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
		Parameter 1:
			Name: filter
			Type: System.Func`2<ProjectM.Network.User, System.Boolean>
			Default Value: 
	Method: AdminDeauth:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FD5B0
		Ram Offset 0x1825fe7b0
		Virtual Method Slot: 65535

	Method: AuthUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FD840
		Ram Offset 0x1825fea40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: characterName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: adminLevelString
			Type: System.String
			Default Value: 
	Method: AdminOnly:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FD600
		Ram Offset 0x1825fe800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: Kick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FE120
		Ram Offset 0x1825ff320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BanCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FDB60
		Ram Offset 0x1825fed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BanUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FDC80
		Ram Offset 0x1825fee80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: Unban:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02600F10
		Ram Offset 0x182602110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Banned:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FDCF0
		Ram Offset 0x1825feef0
		Virtual Method Slot: 65535

	Method: PerformanceTestChunks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025FF600
		Ram Offset 0x182600800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distBetweenSamples
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: testMode
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E29050
		Ram Offset 0x181e2a250
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02600490
		Ram Offset 0x182601690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02600600
		Ram Offset 0x182601800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02600730
		Ram Offset 0x182601930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02600740
		Ram Offset 0x182601940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeDisconnected
			Type: System.Boolean
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x025FEE90
		Ram Offset 0x182600090
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02600960
		Ram Offset 0x182601b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSuggestCharacterNames_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02600C50
		Ram Offset 0x182601e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAuthUser_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02600AF0
		Ram Offset 0x182601cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__2_0_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02600DB0
		Ram Offset 0x182601fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_00000035$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025FE080
		Ram Offset 0x1825ff280
		Virtual Method Slot: 65535
