Type: GraphEventBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphEventBuilder
	System.Void .ctor(System.String durationBlackboardGuid, System.String timeBlackboardGuid)

		base..ctor()
		this._DurationParameterGuid = durationBlackboardGuid
		this._TimeParameterGuid = timeBlackboardGuid



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		System.String _DurationParameterGuid = this._DurationParameterGuid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_DurationParameterGuid) //(String guid)
		System.String _TimeParameterGuid = this._TimeParameterGuid
		this.GraphDurationIndex = registerIndex

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_TimeParameterGuid) //(String guid)
		this.GraphTimeIndex = registerIndex2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphEventBuilder
	Stunlock.Sequencer.NodeTypeEnum GetNodeType()
		return 13



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.GraphEventBuilder
	System.String GetDebugName()
		Stunlock.Sequencer.GraphPlaybackType playbackType = this.PlaybackType

		System.String string = System.String.Format("Graph ({0})", playbackType) //(String format, Object arg0)
		return string


