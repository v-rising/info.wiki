Type: Stunlock.Sequencer.SequenceBuilder:
	Base Class: 
		System.Object

	Interfaces:

	Field: SequenceAssetGuid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BlackboardBuilder
		Type: Stunlock.Sequencer.BlackboardBuilder
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RootNode
		Type: Stunlock.Sequencer.FlowEventBuilder
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PlayInFlyMode
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PlayOnStealthedUnits
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E612A0
		Ram Offset 0x182e624a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceAssetGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: rootNode
			Type: Stunlock.Sequencer.FlowEventBuilder
			Default Value: 
		Parameter 2:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 3:
			Name: playInFlyMode
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: playOnStealthedUnits
			Type: System.Boolean
			Default Value: 
	Method: BuildSequence:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.SequencerEventBuilder[]
		File Offset 0x02E5E440
		Ram Offset 0x182e5f640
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
			Name: sequenceName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: sequenceEditorObject
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: GetEventsOfType:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x01940610
		Ram Offset 0x181941810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequencerEvents
			Type: System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder>
			Default Value: 