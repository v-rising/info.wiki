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
		File Offset 0x01228840
		Ram Offset 0x181229440
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01229230
		Ram Offset 0x181229e30
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01229330
		Ram Offset 0x181229f30
		Virtual Method Slot: 13

	Method: UpdateInterrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0122AC60
		Ram Offset 0x18122b860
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
		File Offset 0x0122A9B0
		Ram Offset 0x18122b5b0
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
		File Offset 0x0122AE90
		Ram Offset 0x18122ba90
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
		File Offset 0x01227DA0
		Ram Offset 0x1812289a0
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
		File Offset 0x01229DF0
		Ram Offset 0x18122a9f0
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
		File Offset 0x01228200
		Ram Offset 0x181228e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Interrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012284E0
		Ram Offset 0x1812290e0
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
		File Offset 0x0122A5E0
		Ram Offset 0x18122b1e0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x012286B0
		Ram Offset 0x1812292b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0122A770
		Ram Offset 0x18122b370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000285$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01228490
		Ram Offset 0x181229090
		Virtual Method Slot: 65535
