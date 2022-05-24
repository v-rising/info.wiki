Type: ProjectM.StatChangeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.StatChangeSystem/CallStatChangeListener
		ProjectM.StatChangeSystem/StatChangeSort
		ProjectM.StatChangeSystem/<>c__DisplayClass12_0
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_ApplyStatChanges_LambdaJob1

	Static Field: DebuggingActive
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DamageTakenEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MergedChanges
		Type: Unity.Collections.NativeList`1<ProjectM.StatChangeEvent>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MergedChangeEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ListenersToCall
		Type: Unity.Collections.NativeList`1<ProjectM.StatChangeSystem/CallStatChangeListener>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>MergeStatChanges_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ApplyStatChanges_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>ApplyStatChanges_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_23
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F2DF0
		Ram Offset 0x1847f39f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F2FF0
		Ram Offset 0x1847f3bf0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F3070
		Ram Offset 0x1847f3c70
		Virtual Method Slot: 13

	Method: ApplyStatChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F1110
		Ram Offset 0x1847f1d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: statChanges
			Type: Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent>
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: currentTime
			Type: System.Double
			Default Value: 
	Method: MergeStatChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F2820
		Ram Offset 0x1847f3420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: statChanges
			Type: Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent>
			Default Value: 
		Parameter 2:
			Name: mergedChangeEntities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: mergedChanges
			Type: Unity.Collections.NativeList`1<ProjectM.StatChangeEvent>
			Default Value: 
	Method: ApplyBloodChangeToEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047EDF70
		Ram Offset 0x1847eeb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: statChange
			Type: ProjectM.StatChangeEvent
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: ApplyEnergyChangeToEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047EEEC0
		Ram Offset 0x1847efac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: statChange
			Type: ProjectM.StatChangeEvent
			Default Value: 
	Method: ApplyHealthChangeToEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047EF1A0
		Ram Offset 0x1847efda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: statChange
			Type: ProjectM.StatChangeEvent
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: currentTime
			Type: System.Double
			Default Value: 
	Method: FetchResourceYieldFactor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChange
			Type: ProjectM.StatChangeEvent
			Default Value: 
		Parameter 1:
			Name: unitStats
			Type: ProjectM.UnitStats
			Default Value: 
		Parameter 2:
			Name: resourceFactorMaterial
			Type: System.Single
			Default Value: 
	Method: KillEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F2450
		Ram Offset 0x1847f3050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: killer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: currentTime
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: killImmortals
			Type: System.Boolean
			Default Value: False
	Method: KillOrDestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F25C0
		Ram Offset 0x1847f31c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: killer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: killerSource
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: currentTime
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: killImmortals
			Type: System.Boolean
			Default Value: False
	Method: KillEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F1B20
		Ram Offset 0x1847f2720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: killer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: health
			Type: ProjectM.Health
			Default Value: 
		Parameter 4:
			Name: healthConstants
			Type: ProjectM.HealthConstants
			Default Value: 
		Parameter 5:
			Name: currentTime
			Type: System.Double
			Default Value: 
		Parameter 6:
			Name: spellSource
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: ragdollSettings
			Type: ProjectM.RagdollSourceSetting
			Default Value: 
		Parameter 8:
			Name: forceModifier
			Type: System.Single
			Default Value: 0
		Parameter 9:
			Name: killImmortals
			Type: System.Boolean
			Default Value: False
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047F2A90
		Ram Offset 0x1847f3690
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForApplyStatChanges_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047F3800
		Ram Offset 0x1847f4400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_MergeStatChanges_RunWithoutJobSystem_000010FA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F1AD0
		Ram Offset 0x1847f26d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyStatChanges_LambdaJob1_RunWithoutJobSystem_00001101$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F1A80
		Ram Offset 0x1847f2680
		Virtual Method Slot: 65535
