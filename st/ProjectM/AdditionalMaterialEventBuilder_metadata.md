Type: ProjectM.Sequencer.AdditionalMaterialEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OutputEntityParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RendererMask
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: CopyNormalMap
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: CopyBaseMap
		Type: System.Boolean
		Offset in Defining Type: 0x79
		Has Default: False

	Field: ShadowCastingMode
		Type: UnityEngine.Rendering.ShadowCastingMode
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: _AdditionalFakeEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 4

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04952A70
		Ram Offset 0x184953670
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
	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04952AC0
		Ram Offset 0x1849536c0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
