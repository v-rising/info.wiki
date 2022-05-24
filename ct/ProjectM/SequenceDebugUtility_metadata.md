Type: ProjectM.Sequencer.Debugging.SequenceDebugUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetPrintableSequenceState:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02E6E360
		Ram Offset 0x182e6f560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AppendStateRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E6CEA0
		Ram Offset 0x182e6e0a0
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
			Name: sequenceBlob
			Type: Stunlock.Sequencer.SequenceBlob
			Default Value: 
		Parameter 3:
			Name: eventStates
			Type: Unity.Collections.NativeArray`1<Stunlock.Sequencer.EventStateElement>
			Default Value: 
		Parameter 4:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 5:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: indentation
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: AppendBlackboardData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E6CA70
		Ram Offset 0x182e6dc70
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
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 3:
			Name: sequenceAsset
			Type: Stunlock.Sequencer.SequenceAsset
			Default Value: 
		Parameter 4:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: GetBlackboardEntryString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02E6DAD0
		Ram Offset 0x182e6ecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 1:
			Name: registerType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: groupName
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: name
			Type: System.String
			Default Value: 