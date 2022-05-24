Type: ProjectM.Sequencer.SequenceNodeOverrideData:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceNodeOverrideData/<>c__DisplayClass12_0

	Field: PlayOnStealthedUnits
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlayInFlyMode
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: AnimationCollectionGUID
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ParticleNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ScreenShakeNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaterialChangeNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SoundNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AnimationNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AnimatorParameterNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FullscreenEffectNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: VoiceNodeOverrides
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BlackboardParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameterMapper>
		Offset in Defining Type: 0x60
		Has Default: False

	Method: GetOverrideDataIfExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CCFD60
		Ram Offset 0x184cd0960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGUID
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: overiddenDuration
			Type: System.Boolean
			Default Value: 
	Method: GetParticleOverrides:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ParticleNodeOverride
		File Offset 0x04CD1140
		Ram Offset 0x184cd1d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetParticlePrefab:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x04CD1300
		Ram Offset 0x184cd1f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: originalPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: useOverride
			Type: System.Boolean
			Default Value: 
	Method: GetVisualEffectParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>
		File Offset 0x04CD1A40
		Ram Offset 0x184cd2640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleNodeGUID
			Type: System.String
			Default Value: 
	Method: GetScreenShake:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x04CD14F0
		Ram Offset 0x184cd20f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetSoundEvent:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FmodEvent
		File Offset 0x04CD16B0
		Ram Offset 0x184cd22b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: originalFmodEvent
			Type: Stunlock.Fmod.FmodEvent
			Default Value: 
	Method: GetAnimationName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCDB20
		Ram Offset 0x184cce720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: animationName
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationType:
		Accessibility: Public
		Return Type: System.Nullable`1<ProjectM.AnimationTypeEnum>
		File Offset 0x04CD0D60
		Ram Offset 0x184cd1960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendInTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x04CD01F0
		Ram Offset 0x184cd0df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendOutTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x04CD05D0
		Ram Offset 0x184cd11d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendOutIfRunningTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x04CD03E0
		Ram Offset 0x184cd0fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationExitIfRunning:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x04CD09B0
		Ram Offset 0x184cd15b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationLayers:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData_Override>
		File Offset 0x04CD0BA0
		Ram Offset 0x184cd17a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationDuration:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x04CD07C0
		Ram Offset 0x184cd13c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenChestAimIk:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x04CD0F50
		Ram Offset 0x184cd1b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverriddenAnimatorParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCFB90
		Ram Offset 0x184cd0790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetSoundNodeOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundNodeOverride
		File Offset 0x04CD1880
		Ram Offset 0x184cd2480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetAnimationOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimationNodeOverride
		File Offset 0x04CCDCF0
		Ram Offset 0x184cce8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetAnimatorParameterOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
		File Offset 0x04CCDEB0
		Ram Offset 0x184cceab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetMaterialChangeOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.MaterialChangeNodeOverride
		File Offset 0x04CCF9D0
		Ram Offset 0x184cd05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetFullscreenEffect:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
		File Offset 0x04CCEDA0
		Ram Offset 0x184ccf9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetVoiceType:
		Accessibility: Public
		Return Type: ProjectM.VoiceOverType
		File Offset 0x04CD1E00
		Ram Offset 0x184cd2a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: originalVoiceType
			Type: ProjectM.VoiceOverType
			Default Value: 
	Method: GetVoiceNodeOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.VoiceNodeOverride
		File Offset 0x04CD1C40
		Ram Offset 0x184cd2840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CCE070
		Ram Offset 0x184ccec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: GetGameObjectReferences:
		Accessibility: Assembly
		Return Type: UnityEngine.GameObject[]
		File Offset 0x04CCEF60
		Ram Offset 0x184ccfb60
		Virtual Method Slot: 65535

	Method: HasOverrides:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CD1FF0
		Ram Offset 0x184cd2bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequence
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: NodeExistsInExposedNodes:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04CD3580
		Ram Offset 0x184cd4180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exposedNodes
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
			Default Value: 
		Parameter 1:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: ParameterExistsInExposedParameters:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04CD3630
		Ram Offset 0x184cd4230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exposedParameters
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>
			Default Value: 
		Parameter 1:
			Name: parameterGuid
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CD36E0
		Ram Offset 0x184cd42e0
		Virtual Method Slot: 65535
