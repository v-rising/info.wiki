Type: Stunlock.Sequencer.SequencerEventBuilder:
	Base Class: 
		System.Object

	Interfaces:

	Field: DurationParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x10
		Has Default: False

	Field: NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: NodeIndexOfType
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: IsInfiniteDuration
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PlayOnStealthedUnits
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Method: ConvertParameter:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E49D10
		Ram Offset 0x181e4af10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: Stunlock.Sequencer.BlackboardParameterBuilder
			Default Value: 
		Parameter 1:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: GetOrAddDynamicBuffer:
		Accessibility: Family
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAssetReference:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01E49B50
		Ram Offset 0x181e4ad50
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
			Name: asset
			Type: UnityEngine.Object
			Default Value: 
	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
