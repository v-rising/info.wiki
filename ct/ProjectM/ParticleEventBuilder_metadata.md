Type: ProjectM.Sequencer.ParticleEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Static Field: DebugDisable
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: VisualEffectParameters
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LineRenderers
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Prefab
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HideOutsideVision
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PositionParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RotationParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ScaleParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OutputEntityParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC3760
		Ram Offset 0x182ac4960
		Virtual Method Slot: 5

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 3:
			Name: sequenceEditorObject
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02AC3A40
		Ram Offset 0x182ac4c40
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC3AB0
		Ram Offset 0x182ac4cb0
		Virtual Method Slot: 65535
