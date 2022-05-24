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
		File Offset 0x01176CF0
		Ram Offset 0x1811778f0
		Virtual Method Slot: 14

	Method: TestCollecitonChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117B8E0
		Ram Offset 0x18117c4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: System.Int32
			Default Value: 
	Method: TestCollectionChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117BD30
		Ram Offset 0x18117c930
		Virtual Method Slot: 65535

	Method: TestCollectionChecks2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117BCD0
		Ram Offset 0x18117c8d0
		Virtual Method Slot: 65535

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 17

	Method: LogStatChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01176CB0
		Ram Offset 0x1811778b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: InterruptAbilityServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01176930
		Ram Offset 0x181177530
		Virtual Method Slot: 65535

	Method: ShowPhysicsCasts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117A960
		Ram Offset 0x18117b560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ClearAbilityGroups:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01175560
		Ram Offset 0x181176160
		Virtual Method Slot: 65535

	Method: GetAbilityGroupsSuggestion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01176540
		Ram Offset 0x181177140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: PersistenceDebuggingEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011782B0
		Ram Offset 0x181178eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: SetAbilityGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01179DB0
		Ram Offset 0x18117a9b0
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
		File Offset 0x01179B70
		Ram Offset 0x18117a770
		Virtual Method Slot: 65535

	Method: ResetCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011786B0
		Ram Offset 0x1811792b0
		Virtual Method Slot: 65535

	Method: GetAllValidEvents:
		Accessibility: Private
		Return Type: System.Type[]
		File Offset 0x011767C0
		Ram Offset 0x1811773c0
		Virtual Method Slot: 65535

	Method: CreateCrappyEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01175B40
		Ram Offset 0x181176740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.String
			Default Value: 
	Method: TryFindFieldOfType:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00568120
		Ram Offset 0x180568d20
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
		File Offset 0x011783E0
		Ram Offset 0x181178fe0
		Virtual Method Slot: 65535

	Method: SetWallpaper:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117A2C0
		Ram Offset 0x18117aec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: styleIndex
			Type: System.Int32
			Default Value: 
	Method: ShowCollision:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117A620
		Ram Offset 0x18117b220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowPlacement:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117AA60
		Ram Offset 0x18117b660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTileCollisionHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117ADC0
		Ram Offset 0x18117b9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTranslations:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117B070
		Ram Offset 0x18117bc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTranslationsLocalToWorldDiff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117AF00
		Ram Offset 0x18117bb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117A740
		Ram Offset 0x18117b340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowMapCollisionRadius:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117A850
		Ram Offset 0x18117b450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowSunDamageRays:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117ACB0
		Ram Offset 0x18117b8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowRoofDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117AB70
		Ram Offset 0x18117b770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: LogPrioritization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01176B30
		Ram Offset 0x181177730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enable
			Type: System.Boolean
			Default Value: 
	Method: ShowWorldPathfindingBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117B180
		Ram Offset 0x18117bd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Int32
			Default Value: 
	Method: ShowWorldTileCollisionBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00568020
		Ram Offset 0x180568c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Int32
			Default Value: 
	Method: TeleportToPatrol:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117B5F0
		Ram Offset 0x18117c1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: patrolId
			Type: System.String
			Default Value: 
	Method: TeleportToPatrolArgumentHandling:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117B1D0
		Ram Offset 0x18117bdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DD13C0
		Ram Offset 0x180dd1fc0
		Virtual Method Slot: 65535

	Method: <OnCreateConsoleCommands>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117BD90
		Ram Offset 0x18117c990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: suggestions
			Type: Engine.Console.ArgumentSuggestionCollection
			Default Value: 
	Method: <OnCreateConsoleCommands>b__0_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0117BEF0
		Ram Offset 0x18117caf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeDisconnected
			Type: System.Boolean
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01177AA0
		Ram Offset 0x1811786a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPrintRespawnTimers_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0117C010
		Ram Offset 0x18117cc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetWallpaper_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0117C1E0
		Ram Offset 0x18117cde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetWallpaper_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0117C380
		Ram Offset 0x18117cf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TestCollecitonChecks_LambdaJob0_RunWithoutJobSystem_0000023D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011768E0
		Ram Offset 0x1811774e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob0_RunWithoutJobSystem_0000024D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01176840
		Ram Offset 0x181177440
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob1_RunWithoutJobSystem_00000256$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01176890
		Ram Offset 0x181177490
		Virtual Method Slot: 65535
