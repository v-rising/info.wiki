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
		File Offset 0x026E3EC0
		Ram Offset 0x1826e50c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255D720
		Ram Offset 0x18255e920
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026E40D0
		Ram Offset 0x1826e52d0
		Virtual Method Slot: 13

	Method: DropInventoryOnDismantle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026E33B0
		Ram Offset 0x1826e45b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026E4DC0
		Ram Offset 0x1826e5fc0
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
		File Offset 0x026E3BB0
		Ram Offset 0x1826e4db0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026E4FC0
		Ram Offset 0x1826e61c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DropInventoryJob_RunWithoutJobSystem_00000972$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E3B60
		Ram Offset 0x1826e4d60
		Virtual Method Slot: 65535
