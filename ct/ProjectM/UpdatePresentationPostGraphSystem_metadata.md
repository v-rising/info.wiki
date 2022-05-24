Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ParticlePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SoundPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ThisFrameParticles
		Type: ProjectM.Sequencer.ParticleData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LastFrameParticles
		Type: ProjectM.Sequencer.ParticleData
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ParticlePrefabsToWarmup
		Type: Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _ThisFrameSounds
		Type: ProjectM.Sequencer.SoundData
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _LastFrameSounds
		Type: ProjectM.Sequencer.SoundData
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _ThisFrameAdditionalMaterialData
		Type: ProjectM.Sequencer.AdditionalMaterialData
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _LastFrameAdditionalMaterialData
		Type: ProjectM.Sequencer.AdditionalMaterialData
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _ThisFrameVoiceEvents
		Type: ProjectM.Sequencer.VoiceData
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _LastFrameVoiceEvents
		Type: ProjectM.Sequencer.VoiceData
		Offset in Defining Type: 0x188
		Has Default: False

	Field: _VolumeProfileOutput
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VolumeProfileOutput>
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <>CanOutputEntity_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: <>CanOutputEntity_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: <>TheRest_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: <>TheRest_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_44
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_45
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: _SingletonEntityQuery_CameraTarget_46
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x208
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DD1FC0
		Ram Offset 0x181dd31c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DD25D0
		Ram Offset 0x181dd37d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DD2760
		Ram Offset 0x181dd3960
		Virtual Method Slot: 13

	Method: UpdateParticleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD40F0
		Ram Offset 0x181dd52f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleEvent
			Type: ProjectM.Sequencer.ParticleEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: updateData
			Type: Stunlock.Sequencer.UpdateData
			Default Value: 
		Parameter 3:
			Name: visualEffectOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput>
			Default Value: 
		Parameter 4:
			Name: lineRendererOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput>
			Default Value: 
		Parameter 5:
			Name: particleOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleOutput>
			Default Value: 
		Parameter 6:
			Name: warmupPrefabs
			Type: Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference>
			Default Value: 
	Method: UpdateAdditionalMaterial:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD38A0
		Ram Offset 0x181dd4aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: additionalMaterialEvent
			Type: ProjectM.Sequencer.AdditionalMaterialEvent
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: additionalMaterials
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialOutput>
			Default Value: 
	Method: UpdateVolumeProfile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD66E0
		Ram Offset 0x181dd78e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeProfileEvent
			Type: ProjectM.Sequencer.VolumeProfileEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: updateData
			Type: Stunlock.Sequencer.UpdateData
			Default Value: 
		Parameter 3:
			Name: volumeProfileOutput
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VolumeProfileOutput>
			Default Value: 
	Method: UpdateVoiceEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD5ED0
		Ram Offset 0x181dd70d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: voiceEvent
			Type: ProjectM.Sequencer.VoiceEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: thisFrameVoiceEvents
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceEventOutput>
			Default Value: 
	Method: UpdateMaterialChangeEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD3DF0
		Ram Offset 0x181dd4ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: materialChangeEvent
			Type: ProjectM.Sequencer.MaterialChangeEvent
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: materialChanges
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry>
			Default Value: 
	Method: UpdateMaterialPropertyEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD3F30
		Ram Offset 0x181dd5130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: materialPropertyEvent
			Type: ProjectM.Sequencer.MaterialPropertyEvent
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: materialProperties
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry>
			Default Value: 
	Method: UpdateZoomModifierEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD68C0
		Ram Offset 0x181dd7ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cameraTargetSingleton
			Type: ProjectM.CameraTarget
			Default Value: 
		Parameter 1:
			Name: zoomModifierEvent
			Type: ProjectM.Sequencer.ZoomModifierEvent
			Default Value: 
		Parameter 2:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 3:
			Name: zoomModifiers
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier>
			Default Value: 
	Method: UpdateSoundEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD5340
		Ram Offset 0x181dd6540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundEvent
			Type: ProjectM.Sequencer.SoundEvent
			Default Value: 
		Parameter 1:
			Name: input
			Type: Stunlock.Sequencer.InputData
			Default Value: 
		Parameter 2:
			Name: updateData
			Type: Stunlock.Sequencer.UpdateData
			Default Value: 
		Parameter 3:
			Name: soundOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundOutput>
			Default Value: 
		Parameter 4:
			Name: soundParameterOutputs
			Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput>
			Default Value: 
	Method: UpdateSounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD56D0
		Ram Offset 0x181dd68d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: thisFrame
			Type: ProjectM.Sequencer.SoundData
			Default Value: 
		Parameter 2:
			Name: lastFrame
			Type: ProjectM.Sequencer.SoundData
			Default Value: 
		Parameter 3:
			Name: soundPrefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateVoiceEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD6010
		Ram Offset 0x181dd7210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: thisFrame
			Type: ProjectM.Sequencer.VoiceData
			Default Value: 
		Parameter 2:
			Name: lastFrame
			Type: ProjectM.Sequencer.VoiceData
			Default Value: 
	Method: UpdateParticles:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD47A0
		Ram Offset 0x181dd59a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: thisFrame
			Type: ProjectM.Sequencer.ParticleData
			Default Value: 
		Parameter 2:
			Name: lastFrame
			Type: ProjectM.Sequencer.ParticleData
			Default Value: 
		Parameter 3:
			Name: particlePrefabsToWarmup
			Type: Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference>
			Default Value: 
		Parameter 4:
			Name: _ParticlePrefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateAdditionalMaterials:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD3A10
		Ram Offset 0x181dd4c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: thisFrame
			Type: ProjectM.Sequencer.AdditionalMaterialData
			Default Value: 
		Parameter 2:
			Name: lastFrame
			Type: ProjectM.Sequencer.AdditionalMaterialData
			Default Value: 
		Parameter 3:
			Name: entityAssociationIdCounter
			Type: Unity.Collections.NativeReference`1<System.Int32>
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
		File Offset 0x01DD1C80
		Ram Offset 0x181dd2e80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCanOutputEntity_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DD34A0
		Ram Offset 0x181dd46a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTheRest_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DD36A0
		Ram Offset 0x181dd48a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CanOutputEntity_RunWithoutJobSystem_00002307$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD1BE0
		Ram Offset 0x181dd2de0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TheRest_RunWithoutJobSystem_00002310$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD1C30
		Ram Offset 0x181dd2e30
		Virtual Method Slot: 65535
