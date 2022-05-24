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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: AddGameObjectReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC5EE0
		Ram Offset 0x182ac70e0
		Virtual Method Slot: 6

		Parameter 0:
			Name: references
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ParticleNodeOverride
		File Offset 0x02AC6070
		Ram Offset 0x182ac7270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeGuid
			Type: System.String
			Default Value: 
	Method: CreateDefault:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.ParticleNodeOverride
		File Offset 0x02AC5F90
		Ram Offset 0x182ac7190
		Virtual Method Slot: 65535

	Method: GetVFXParametersAsSequenceEditorVisualEffects:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>
		File Offset 0x02AC6590
		Ram Offset 0x182ac7790
		Virtual Method Slot: 65535

	Method: GetVisualEffectData:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>
		File Offset 0x02AC67D0
		Ram Offset 0x182ac79d0
		Virtual Method Slot: 65535

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02AC6120
		Ram Offset 0x182ac7320
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
