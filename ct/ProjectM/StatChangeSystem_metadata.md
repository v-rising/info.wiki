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
		File Offset 0x01E38A10
		Ram Offset 0x181e39c10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E38C10
		Ram Offset 0x181e39e10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E38C90
		Ram Offset 0x181e39e90
		Virtual Method Slot: 13

	Method: ApplyStatChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E36D30
		Ram Offset 0x181e37f30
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
		File Offset 0x01E38440
		Ram Offset 0x181e39640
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
		File Offset 0x01E33B90
		Ram Offset 0x181e34d90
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
		File Offset 0x01E34AE0
		Ram Offset 0x181e35ce0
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
		File Offset 0x01E34DC0
		Ram Offset 0x181e35fc0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x01E38070
		Ram Offset 0x181e39270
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
		File Offset 0x01E381E0
		Ram Offset 0x181e393e0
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
		File Offset 0x01E37740
		Ram Offset 0x181e38940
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E386B0
		Ram Offset 0x181e398b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForApplyStatChanges_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E39420
		Ram Offset 0x181e3a620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_MergeStatChanges_RunWithoutJobSystem_000010FA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E376F0
		Ram Offset 0x181e388f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyStatChanges_LambdaJob1_RunWithoutJobSystem_00001101$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E376A0
		Ram Offset 0x181e388a0
		Virtual Method Slot: 65535
