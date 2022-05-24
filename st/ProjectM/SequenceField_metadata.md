Type: ProjectM.Sequencer.SequenceField:
	Base Class: 
		System.Object

	Interfaces:

	Field: Sequence
		Type: ProjectM.Sequencer.SequenceEditorObject
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OverrideData
		Type: ProjectM.Sequencer.SequenceNodeOverrideData
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.SequenceGUID
		File Offset 0x04CBC290
		Ram Offset 0x184cbce90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBC370
		Ram Offset 0x184cbcf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 2:
			Name: sequenceGUID
			Type: ProjectM.SequenceGUID
			Default Value: 
	Method: GetGameObjectReferences:
		Accessibility: Assembly
		Return Type: UnityEngine.GameObject[]
		File Offset 0x04CBC470
		Ram Offset 0x184cbd070
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBC490
		Ram Offset 0x184cbd090
		Virtual Method Slot: 65535
