Type: ProjectM.SequenceStateExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetBlackboardInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01941CE0
		Ram Offset 0x181942ee0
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
		File Offset 0x019417F0
		Ram Offset 0x1819429f0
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
		File Offset 0x01940FF0
		Ram Offset 0x1819421f0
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
		File Offset 0x02EDF600
		Ram Offset 0x182ee0800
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
		File Offset 0x01941650
		Ram Offset 0x181942850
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