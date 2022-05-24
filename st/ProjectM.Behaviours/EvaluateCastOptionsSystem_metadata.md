Type: ProjectM.Behaviours.EvaluateCastOptionsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
		ProjectM.Behaviours.EvaluateCastOptionsSystem/Candidate
		ProjectM.Behaviours.EvaluateCastOptionsSystem/<>c__DisplayClass19_0
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Cleanup
		ProjectM.Behaviours.EvaluateCastOptionsSystem/ProjectM.Behaviours.<>c__DisplayClass_Evaluation

	Static Field: REQUEST_TIMEOUT_FRAMES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Static Field: DEG_135
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 135

	Static Field: DEG_90
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 90

	Static Field: DEG_45
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 45

	Static Field: DEG_10
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionDetectionSystem
		Type: ProjectM.CollisionDetectionSystem_Server
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>Cleanup_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>Cleanup_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>Evaluation_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>Evaluation_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0103ED70
		Ram Offset 0x18103f970
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0103EFC0
		Ram Offset 0x18103fbc0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0103F070
		Ram Offset 0x18103fc70
		Virtual Method Slot: 13

	Method: FindStateEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0103E2A0
		Ram Offset 0x18103eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 2:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: FindCandidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0103E170
		Ram Offset 0x18103ed70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 2:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: EvaluateGroup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103D550
		Ram Offset 0x18103e150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: stateEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: groupEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 4:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: SuccessDelay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0103F7E0
		Ram Offset 0x1810403e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 2:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: GetCooldown:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0103E830
		Ram Offset 0x18103f430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 1:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: Finish:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0103E430
		Ram Offset 0x18103f030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 2:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 3:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: GetCastOption:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.CastOptionBuffer
		File Offset 0x0103E770
		Ram Offset 0x18103f370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 2:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: GetCandidates:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
		File Offset 0x0103E6B0
		Ram Offset 0x18103f2b0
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
			Name: range
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: Evaluate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103DE00
		Ram Offset 0x18103ea00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conditionContainer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 3:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 4:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
		Parameter 5:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: BreakTie:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0103D1B0
		Ram Offset 0x18103ddb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 2:
			Name: candidates
			Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
			Default Value: 
		Parameter 3:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: EvaluateCandidate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103D360
		Ram Offset 0x18103df60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conditionContainer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 3:
			Name: candidate
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/Candidate
			Default Value: 
		Parameter 4:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 5:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: EvaluateHardCodedConditions:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103D940
		Ram Offset 0x18103e540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 2:
			Name: castOption
			Type: ProjectM.Behaviours.CastOptionBuffer
			Default Value: 
		Parameter 3:
			Name: candidate
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/Candidate
			Default Value: 
		Parameter 4:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: IsAbilityOnCooldown:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103E940
		Ram Offset 0x18103f540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 3:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
	Method: TryGetCurrentAbilityStateEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0103FB50
		Ram Offset 0x181040750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: request
			Type: ProjectM.Behaviours.EvaluateCastOptionsRequest
			Default Value: 
		Parameter 3:
			Name: jobParams
			Type: ProjectM.Behaviours.EvaluateCastOptionsSystem/JobParams
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Entities.Entity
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
		File Offset 0x0103E960
		Ram Offset 0x18103f560
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanup_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0103FB70
		Ram Offset 0x181040770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForEvaluation_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0103FCD0
		Ram Offset 0x1810408d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Cleanup_RunWithoutJobSystem_000005CA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0103E8A0
		Ram Offset 0x18103f4a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Evaluation_RunWithoutJobSystem_000005D3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0103E8F0
		Ram Offset 0x18103f4f0
		Virtual Method Slot: 65535
