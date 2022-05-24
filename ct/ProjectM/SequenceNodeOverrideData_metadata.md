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
		File Offset 0x03673740
		Ram Offset 0x183674940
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
		File Offset 0x03674B20
		Ram Offset 0x183675d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetParticlePrefab:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x03674CE0
		Ram Offset 0x183675ee0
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
		File Offset 0x03675420
		Ram Offset 0x183676620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleNodeGUID
			Type: System.String
			Default Value: 
	Method: GetScreenShake:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ScreenShakeNodeOverride
		File Offset 0x03674ED0
		Ram Offset 0x1836760d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetSoundEvent:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FmodEvent
		File Offset 0x03675090
		Ram Offset 0x183676290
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
		File Offset 0x03671500
		Ram Offset 0x183672700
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
		File Offset 0x03674740
		Ram Offset 0x183675940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendInTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x03673BD0
		Ram Offset 0x183674dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendOutTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x03673FB0
		Ram Offset 0x1836751b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationBlendOutIfRunningTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x03673DC0
		Ram Offset 0x183674fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationExitIfRunning:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x03674390
		Ram Offset 0x183675590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationLayers:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData_Override>
		File Offset 0x03674580
		Ram Offset 0x183675780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenAnimationDuration:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Single>
		File Offset 0x036741A0
		Ram Offset 0x1836753a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverridenChestAimIk:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x03674930
		Ram Offset 0x183675b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetOverriddenAnimatorParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03673570
		Ram Offset 0x183674770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetSoundNodeOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SoundNodeOverride
		File Offset 0x03675260
		Ram Offset 0x183676460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetAnimationOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimationNodeOverride
		File Offset 0x036716D0
		Ram Offset 0x1836728d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetAnimatorParameterOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
		File Offset 0x03671890
		Ram Offset 0x183672a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetMaterialChangeOverride:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.MaterialChangeNodeOverride
		File Offset 0x036733B0
		Ram Offset 0x1836745b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetFullscreenEffect:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
		File Offset 0x03672780
		Ram Offset 0x183673980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetVoiceType:
		Accessibility: Public
		Return Type: ProjectM.VoiceOverType
		File Offset 0x036757E0
		Ram Offset 0x1836769e0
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
		File Offset 0x03675620
		Ram Offset 0x183676820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03671A50
		Ram Offset 0x183672c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: GetGameObjectReferences:
		Accessibility: Assembly
		Return Type: UnityEngine.GameObject[]
		File Offset 0x03672940
		Ram Offset 0x183673b40
		Virtual Method Slot: 65535

	Method: HasOverrides:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036759D0
		Ram Offset 0x183676bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequence
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: NodeExistsInExposedNodes:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03676F60
		Ram Offset 0x183678160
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
		File Offset 0x03677010
		Ram Offset 0x183678210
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
		File Offset 0x036770C0
		Ram Offset 0x1836782c0
		Virtual Method Slot: 65535
