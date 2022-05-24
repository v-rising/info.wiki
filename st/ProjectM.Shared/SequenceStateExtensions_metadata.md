Type: ProjectM.SequenceStateExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetBlackboardInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0055FC10
		Ram Offset 0x180560810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceInstance
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 2:
			Name: blackboardName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 3:
			Name: value
			Type: T
			Default Value: 
	Method: SetBlackboardInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0055F720
		Ram Offset 0x180560320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceInstance
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: blackboardName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 3:
			Name: value
			Type: T
			Default Value: 
	Method: SetBlackboardDefaultValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0055EF20
		Ram Offset 0x18055fb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceInstance
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: defaultValues
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement>
			Default Value: 
		Parameter 2:
			Name: blackboardName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 3:
			Name: value
			Type: T
			Default Value: 
	Method: SetBlackboardDefaultValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01536610
		Ram Offset 0x181537210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceInstance
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: defaultValues
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement>
			Default Value: 
		Parameter 2:
			Name: blackboardName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
		Parameter 4:
			Name: registerType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: SetBlackboardInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0055F580
		Ram Offset 0x180560180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceInstance
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: blackboardInputs
			Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.SequenceInputElement>
			Default Value: 
		Parameter 2:
			Name: blackBoardBuffer
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
			Default Value: 
		Parameter 3:
			Name: blackboardName
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 4:
			Name: value
			Type: T
			Default Value: 