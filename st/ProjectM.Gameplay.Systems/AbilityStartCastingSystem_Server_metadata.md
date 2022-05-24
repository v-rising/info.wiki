Type: ProjectM.AbilityStartCastingSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityStartCastingSystem_Server/ConsumableToRemove
		ProjectM.AbilityStartCastingSystem_Server/Input
		ProjectM.AbilityStartCastingSystem_Server/<>c__DisplayClass32_0
		ProjectM.AbilityStartCastingSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AbilityGroupComboActiveToAdd
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _RemoveAbilityCastStartedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _AbilityCastStartedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _RemoveAbilityCastFinishedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _AbilityCastFinishedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _RemoveAbilityPostCastFinishedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _AbilityPostCastFinishedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _RemoveAbilityCastEndedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _AbilityCastEndedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _RemoveAbilityPostCastEndedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _AbilityPostCastEndedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x178
		Has Default: False

	Field: _RemoveAbilityInterruptedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _AbilityCastInterruptedEvent
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x190
		Has Default: False

	Field: _DamageTakenEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _ConsumablesToRemove
		Type: Unity.Collections.NativeList`1<ProjectM.AbilityStartCastingSystem_Server/ConsumableToRemove>
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1C8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EBE7E0
		Ram Offset 0x180ebf3e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EBF320
		Ram Offset 0x180ebff20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EBF430
		Ram Offset 0x180ec0030
		Virtual Method Slot: 13

	Method: UpdateInterrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC2630
		Ram Offset 0x180ec3230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: abilityBarServer
			Type: ProjectM.AbilityBar_Server
			Default Value: 
		Parameter 4:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 5:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 6:
			Name: isDead
			Type: System.Boolean
			Default Value: 
	Method: UpdateCasts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC1EA0
		Ram Offset 0x180ec2aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
	Method: StartNewCasts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC0940
		Ram Offset 0x180ec1540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: abilityBarServer
			Type: ProjectM.AbilityBar_Server
			Default Value: 
		Parameter 4:
			Name: abilityGroupSlots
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
	Method: Interrupt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBE470
		Ram Offset 0x180ebf070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityBarServer
			Type: ProjectM.AbilityBar_Server
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Casted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBD490
		Ram Offset 0x180ebe090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GiveGlobalCooldown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBDF30
		Ram Offset 0x180ebeb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GiveCooldown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBDCA0
		Ram Offset 0x180ebe8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
	Method: GetCooldownModifier:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00EBDA90
		Ram Offset 0x180ebe690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 3:
			Name: castGroup
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: ignoreCooldownModifier
			Type: System.Boolean
			Default Value: 
	Method: UpdateCombo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC2200
		Ram Offset 0x180ec2e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: UpdateCharges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC20D0
		Ram Offset 0x180ec2cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: abilityGroupSlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
	Method: UpdateEnergyDrain:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC24F0
		Ram Offset 0x180ec30f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: UpdateDurability:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC22B0
		Ram Offset 0x180ec2eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 1:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: SpawnPrefabOnCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EC01F0
		Ram Offset 0x180ec0df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: GiveProgressionOnCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBE010
		Ram Offset 0x180ebec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: shouldConsumeItem
			Type: System.Boolean
			Default Value: 
	Method: ConsumeItemOnCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EBD8E0
		Ram Offset 0x180ebe4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.AbilityStartCastingSystem_Server/Input
			Default Value: 
		Parameter 2:
			Name: abilityBarShared
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: shouldConsumeItem
			Type: System.Boolean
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
		File Offset 0x00EBE6D0
		Ram Offset 0x180ebf2d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EC1C60
		Ram Offset 0x180ec2860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000026C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EBE420
		Ram Offset 0x180ebf020
		Virtual Method Slot: 65535
