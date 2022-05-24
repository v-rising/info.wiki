Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/<>c__DisplayClass6_0
		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _EntitiesToDestroy
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EntitiesToDisable
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _StartSimulationGroupBarrier
		Type: ProjectM.StartSimulationGroupBarrier
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_25
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DF6D0
		Ram Offset 0x1828e08d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DF7D0
		Ram Offset 0x1828e09d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DF820
		Ram Offset 0x1828e0a20
		Virtual Method Slot: 13

	Method: DisableEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028DF030
		Ram Offset 0x1828e0230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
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
		File Offset 0x028DF540
		Ram Offset 0x1828e0740
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DFD70
		Ram Offset 0x1828e0f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000153D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028DF4F0
		Ram Offset 0x1828e06f0
		Virtual Method Slot: 65535
