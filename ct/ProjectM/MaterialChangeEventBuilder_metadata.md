Type: ProjectM.Sequencer.MaterialChangeEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x50
		Has Default: False

	Field: RendererMask
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: CopyNormalMap
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: CopyBaseMap
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: ShadowCastingMode
		Type: UnityEngine.Rendering.ShadowCastingMode
		Offset in Defining Type: 0x64
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFD330
		Ram Offset 0x182efe530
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
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02EFD370
		Ram Offset 0x182efe570
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
