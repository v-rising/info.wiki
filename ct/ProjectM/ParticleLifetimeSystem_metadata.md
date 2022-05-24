Type: ProjectM.Sequencer.ParticleLifetimeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.ParticleLifetimeSystem/ParticleToSpawn
		ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0
		ProjectM.Sequencer.ParticleLifetimeSystem/<>c
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement

	Static Field: MaxAllowedVFXLifetime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: MaxAllowedDecalLifetime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Field: _ParticleParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TrailEmitters
		Type: System.Collections.Generic.List`1<ProjectM.Presentation.Trails.TrailEmitter>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ParticlePool
		Type: ProjectM.Sequencer.ParticlePool
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WarmupPrefabs
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PrintVFXDebugInfo
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LastImportedAssetsCounter
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: <>CheckIfShouldSpawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CheckIfShouldSpawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>UpdateParticleState_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>UpdateParticleState_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>UpdateVisualEffectParameterElement_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>UpdateVisualEffectParameterElement_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>UpdateLineRendererPositionElement_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>UpdateLineRendererPositionElement_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_38
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: get_WarmupPrefabs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC4340
		Ram Offset 0x182ac5540
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC46D0
		Ram Offset 0x182ac58d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC4780
		Ram Offset 0x182ac5980
		Virtual Method Slot: 13

	Method: DestroyParticle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC3B70
		Ram Offset 0x182ac4d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameObject
			Type: UnityEngine.GameObject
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
		File Offset 0x02AC3C10
		Ram Offset 0x182ac4e10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCheckIfShouldSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AC57F0
		Ram Offset 0x182ac69f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateParticleState_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AC5B10
		Ram Offset 0x182ac6d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateVisualEffectParameterElement_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AC5D50
		Ram Offset 0x182ac6f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateLineRendererPositionElement_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AC5980
		Ram Offset 0x182ac6b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CheckIfShouldSpawn_RunWithoutJobSystem_00002273$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC3BC0
		Ram Offset 0x182ac4dc0
		Virtual Method Slot: 65535
