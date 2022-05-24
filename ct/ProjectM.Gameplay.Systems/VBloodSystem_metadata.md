Type: ProjectM.VBloodSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.VBloodSystem/<>c__DisplayClass7_0
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _eventList
		Type: Unity.Collections.NativeList`1<ProjectM.VBloodConsumed>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AllVBloods
		Type: System.Collections.Generic.HashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ClaimVBloodEvents
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>ConsumeBloodJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ConsumeBloodJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02908FD0
		Ram Offset 0x18290a1d0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02909170
		Ram Offset 0x18290a370
		Virtual Method Slot: 13

	Method: UnlockProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02909C30
		Ram Offset 0x18290ae30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: progressionJobData
			Type: ProjectM.ProgressionUtility/UpdateUnlockedJobData
			Default Value: 
		Parameter 3:
			Name: vBloodUnit
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 7:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: logOnDuplicate
			Type: System.Boolean
			Default Value: True
	Method: AddConsumedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02908AE0
		Ram Offset 0x182909ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.VBloodConsumed
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02909130
		Ram Offset 0x18290a330
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02908B30
		Ram Offset 0x182909d30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02909870
		Ram Offset 0x18290aa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForConsumeBloodJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029096E0
		Ram Offset 0x18290a8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02909AA0
		Ram Offset 0x18290aca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 