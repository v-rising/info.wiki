Type: ProjectM.AbilityStartCastingSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityStartCastingSystem_Client/Input
		ProjectM.AbilityStartCastingSystem_Client/<>c__DisplayClass26_0
		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _TryCastAbilities
		Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _RemoveAbilityCastStartedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _AbilityCastStartedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _RemoveAbilityCastFinishedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _AbilityCastFinishedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _RemoveAbilityPostCastFinishedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _AbilityPostCastFinishedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _RemoveAbilityCastEndedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _AbilityCastEndedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _RemoveAbilityPostCastEndedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _AbilityPostCastEndedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _RemoveAbilityInterruptedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _AbilityCastInterruptedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x180
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x190
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BF2180
		Ram Offset 0x182bf3380
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BF2B70
		Ram Offset 0x182bf3d70
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BF2C70
		Ram Offset 0x182bf3e70
		Virtual Method Slot: 13

	Method: UpdateInterrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF45A0
		Ram Offset 0x182bf57a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Client/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 3:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 4:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
	Method: UpdateCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF42F0
		Ram Offset 0x182bf54f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Client/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: UpdateStartCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF47D0
		Ram Offset 0x182bf59d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Client/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 3:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 4:
			Name: abilityGroups
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 6:
			Name: unitStats
			Type: ProjectM.UnitStats
			Default Value: 
	Method: CheckInputAndTryCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF16E0
		Ram Offset 0x182bf28e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Client/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 3:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 4:
			Name: abilityGroups
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 6:
			Name: newCastGroup
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ScrollingCombatText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF3730
		Ram Offset 0x182bf4930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityCastResults
			Type: Unity.Collections.NativeList`1<ProjectM.TryCastResultData>
			Default Value: 
		Parameter 2:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetTimeString:
		Accessibility: Private
		Return Type: Unity.Collections.FixedString512
		File Offset 0x02BF1B40
		Ram Offset 0x182bf2d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Interrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF1E20
		Ram Offset 0x182bf3020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: abilityBarClient
			Type: ProjectM.AbilityBar_Client
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: abilityCastInterruptedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: abilityCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: abilityPostCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: debugData
			Type: ProjectM.DebugData
			Default Value: 
	Method: TryCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BF3F20
		Ram Offset 0x182bf5120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 1:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: abilityGroups
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 3:
			Name: tryCastAbilities
			Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 4:
			Name: abilityGetters
			Type: ProjectM.AbilityGetters
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02BF1FF0
		Ram Offset 0x182bf31f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BF40B0
		Ram Offset 0x182bf52b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000285$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BF1DD0
		Ram Offset 0x182bf2fd0
		Virtual Method Slot: 65535
