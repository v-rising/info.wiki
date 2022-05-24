Type: ProjectM.ServerConsoleCommandSystem:
	Base Class: 
		ProjectM.GameplayConsoleCommandSystem

	Interfaces:

	Nested Types:
		ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass1_0
		ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass17_0
		ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass18_0
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1

	Field: <>TestCollecitonChecks_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>PrintRespawnTimers_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>PrintRespawnTimers_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>SetWallpaper_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>SetWallpaper_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>SetWallpaper_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>SetWallpaper_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SingletonEntityQuery_DebugShowPhysicsCasts_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SingletonEntityQuery_PersistenceDebuggingEnabled_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A55A30
		Ram Offset 0x182a56c30
		Virtual Method Slot: 14

	Method: TestCollecitonChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5A620
		Ram Offset 0x182a5b820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: System.Int32
			Default Value: 
	Method: TestCollectionChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5AA70
		Ram Offset 0x182a5bc70
		Virtual Method Slot: 65535

	Method: TestCollectionChecks2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5AA10
		Ram Offset 0x182a5bc10
		Virtual Method Slot: 65535

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 17

	Method: LogStatChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A559F0
		Ram Offset 0x182a56bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: InterruptAbilityServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A55670
		Ram Offset 0x182a56870
		Virtual Method Slot: 65535

	Method: ShowPhysicsCasts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A596A0
		Ram Offset 0x182a5a8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ClearAbilityGroups:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A542A0
		Ram Offset 0x182a554a0
		Virtual Method Slot: 65535

	Method: GetAbilityGroupsSuggestion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A55280
		Ram Offset 0x182a56480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: PersistenceDebuggingEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A56FF0
		Ram Offset 0x182a581f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: SetAbilityGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A58AF0
		Ram Offset 0x182a59cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: ability
			Type: System.String
			Default Value: 
	Method: Respawn:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A588B0
		Ram Offset 0x182a59ab0
		Virtual Method Slot: 65535

	Method: ResetCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A573F0
		Ram Offset 0x182a585f0
		Virtual Method Slot: 65535

	Method: GetAllValidEvents:
		Accessibility: Private
		Return Type: System.Type[]
		File Offset 0x02A55500
		Ram Offset 0x182a56700
		Virtual Method Slot: 65535

	Method: CreateCrappyEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A54880
		Ram Offset 0x182a55a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.String
			Default Value: 
	Method: TryFindFieldOfType:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0194A1F0
		Ram Offset 0x18194b3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: dataPtr
			Type: System.Byte*
			Default Value: 
		Parameter 2:
			Name: modificationFieldPtr
			Type: TFieldType*
			Default Value: 
	Method: PrintRespawnTimers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A57120
		Ram Offset 0x182a58320
		Virtual Method Slot: 65535

	Method: SetWallpaper:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59000
		Ram Offset 0x182a5a200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: styleIndex
			Type: System.Int32
			Default Value: 
	Method: ShowCollision:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59360
		Ram Offset 0x182a5a560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowPlacement:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A597A0
		Ram Offset 0x182a5a9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTileCollisionHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59B00
		Ram Offset 0x182a5ad00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTranslations:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59DB0
		Ram Offset 0x182a5afb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTranslationsLocalToWorldDiff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59C40
		Ram Offset 0x182a5ae40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59480
		Ram Offset 0x182a5a680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowMapCollisionRadius:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59590
		Ram Offset 0x182a5a790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowSunDamageRays:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A599F0
		Ram Offset 0x182a5abf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowRoofDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A598B0
		Ram Offset 0x182a5aab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: LogPrioritization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A55870
		Ram Offset 0x182a56a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enable
			Type: System.Boolean
			Default Value: 
	Method: ShowWorldPathfindingBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59EC0
		Ram Offset 0x182a5b0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Int32
			Default Value: 
	Method: ShowWorldTileCollisionBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0194A0F0
		Ram Offset 0x18194b2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Int32
			Default Value: 
	Method: TeleportToPatrol:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5A330
		Ram Offset 0x182a5b530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: patrolId
			Type: System.String
			Default Value: 
	Method: TeleportToPatrolArgumentHandling:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A59F10
		Ram Offset 0x182a5b110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0260B560
		Ram Offset 0x18260c760
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5AAD0
		Ram Offset 0x182a5bcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__0_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A5AC30
		Ram Offset 0x182a5be30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeDisconnected
			Type: System.Boolean
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A567E0
		Ram Offset 0x182a579e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPrintRespawnTimers_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A5AD50
		Ram Offset 0x182a5bf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetWallpaper_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A5AF20
		Ram Offset 0x182a5c120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetWallpaper_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A5B0C0
		Ram Offset 0x182a5c2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TestCollecitonChecks_LambdaJob0_RunWithoutJobSystem_0000023D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A55620
		Ram Offset 0x182a56820
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob0_RunWithoutJobSystem_0000024D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A55580
		Ram Offset 0x182a56780
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob1_RunWithoutJobSystem_00000256$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A555D0
		Ram Offset 0x182a567d0
		Virtual Method Slot: 65535
