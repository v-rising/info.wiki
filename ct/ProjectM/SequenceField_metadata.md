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
		File Offset 0x0365FC50
		Ram Offset 0x183660e50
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
		File Offset 0x0365FD30
		Ram Offset 0x183660f30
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
		File Offset 0x0365FE30
		Ram Offset 0x183661030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365FE50
		Ram Offset 0x183661050
		Virtual Method Slot: 65535
