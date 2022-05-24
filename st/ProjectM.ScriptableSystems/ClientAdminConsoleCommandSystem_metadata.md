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
		File Offset 0x00DC3F20
		Ram Offset 0x180dc4b20
		Virtual Method Slot: 18

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00DC40C0
		Ram Offset 0x180dc4cc0
		Virtual Method Slot: 14

	Method: DebugViewEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3B90
		Ram Offset 0x180dc4790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ToggleDebugViewMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC5E20
		Ram Offset 0x180dc6a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryString
			Type: System.String
			Default Value: 
	Method: InitializeDebugViewModeCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3C20
		Ram Offset 0x180dc4820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultConsoleCommand
			Type: Engine.Console.DefaultConsoleCommand
			Default Value: 
	Method: Observe:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC4070
		Ram Offset 0x180dc4c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: System.Int32
			Default Value: 
	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00DC34B0
		Ram Offset 0x180dc40b0
		Virtual Method Slot: 17

	Method: TryFindUserWithName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00DC5FD0
		Ram Offset 0x180dc6bd0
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
		File Offset 0x00DC5CA0
		Ram Offset 0x180dc68a0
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
		File Offset 0x00DC3400
		Ram Offset 0x180dc4000
		Virtual Method Slot: 65535

	Method: AuthUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3690
		Ram Offset 0x180dc4290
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
		File Offset 0x00DC3450
		Ram Offset 0x180dc4050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: Kick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3F70
		Ram Offset 0x180dc4b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BanCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC39B0
		Ram Offset 0x180dc45b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BanUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3AD0
		Ram Offset 0x180dc46d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: Unban:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC6D60
		Ram Offset 0x180dc7960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Banned:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC3B40
		Ram Offset 0x180dc4740
		Virtual Method Slot: 65535

	Method: PerformanceTestChunks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC5450
		Ram Offset 0x180dc6050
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
		File Offset 0x00DC6FA0
		Ram Offset 0x180dc7ba0
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC62E0
		Ram Offset 0x180dc6ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC6450
		Ram Offset 0x180dc7050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC6580
		Ram Offset 0x180dc7180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__2_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DC6590
		Ram Offset 0x180dc7190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeDisconnected
			Type: System.Boolean
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00DC4CE0
		Ram Offset 0x180dc58e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAllowed_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DC67B0
		Ram Offset 0x180dc73b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSuggestCharacterNames_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DC6AA0
		Ram Offset 0x180dc76a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAuthUser_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DC6940
		Ram Offset 0x180dc7540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_For<OnCreateConsoleCommands>b__2_0_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DC6C00
		Ram Offset 0x180dc7800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_00000035$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DC3ED0
		Ram Offset 0x180dc4ad0
		Virtual Method Slot: 65535
