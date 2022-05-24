Type: ProjectM.VerifyingDismantleAbilitySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VerifyingDismantleAbilitySystem/DropInventoryJob
		ProjectM.VerifyingDismantleAbilitySystem/<>c__DisplayClass9_0
		ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob

	Field: _QueryAbilityCastFinishedEvent
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>DropInventoryJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A92DF0
		Ram Offset 0x184a939f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D86470
		Ram Offset 0x180d87070
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A93000
		Ram Offset 0x184a93c00
		Virtual Method Slot: 13

	Method: DropInventoryOnDismantle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A922E0
		Ram Offset 0x184a92ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A93CF0
		Ram Offset 0x184a948f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dismantleAbility
			Type: ProjectM.DismantleAbility
			Default Value: 
		Parameter 2:
			Name: entityOwner
			Type: ProjectM.EntityOwner
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A92AE0
		Ram Offset 0x184a936e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A93EF0
		Ram Offset 0x184a94af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DropInventoryJob_RunWithoutJobSystem_00000972$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A92A90
		Ram Offset 0x184a93690
		Virtual Method Slot: 65535
