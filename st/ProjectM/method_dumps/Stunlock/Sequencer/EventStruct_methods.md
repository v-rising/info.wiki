Type: EventStruct


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.EventStruct
	System.Boolean RanLastFrame(System.Int32 currentFrame)
		System.Int32 local2 = currentFrame - 1
		System.Boolean local3 = this.LastFrameRun == local2
		return local3



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.EventStruct
	System.Single GetScaledDuration(Stunlock.Sequencer.Blackboard& blackboard)

		System.Single single = .Read<System.Single>()
		return single


