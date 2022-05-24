Type: ProjectM.Sequencer.ParticleNodeOverride:
	Base Class: 
		ProjectM.Sequencer.SequenceNodeOverride

	Interfaces:

	Field: GUID
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ParticleSystem
		Type: UnityEngine.ParticleSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseScale_Override
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Scale_Override
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: VisualEffectParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: AddGameObjectReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B666A0
		Ram Offset 0x184b672a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: references
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ParticleNodeOverride
		File Offset 0x04B66830
		Ram Offset 0x184b67430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ParticleNodeOverride
		File Offset 0x04B66750
		Ram Offset 0x184b67350
		Virtual Method Slot: 65535

	Method: GetVFXParametersAsSequenceEditorVisualEffects:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
		File Offset 0x04B66D50
		Ram Offset 0x184b67950
		Virtual Method Slot: 65535

	Method: GetVisualEffectData:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>
		File Offset 0x04B66F90
		Ram Offset 0x184b67b90
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04B668E0
		Ram Offset 0x184b674e0
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
