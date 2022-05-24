Type: SoundEventBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		ProjectM.Sequencer.SequenceSoundNodeParameter_Runtime[] parameters = this.Parameters
		ulong local15 = 0

		while (local15 < parameters.Length)
		    local15 += 1
		    local15 += parameters

		    Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter(local15, blackboardBuilder) //(BlackboardParameterBuilder& parameter, BlackboardBuilder blackboardBuilder)
		    ProjectM.Sequencer.SequenceSoundNodeParameter_Runtime[] parameters2 = this.Parameters
		    local15 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundEventBuilder
	Stunlock.Sequencer.NodeTypeEnum GetNodeType()
		return 6



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundEventBuilder
	System.String GetDebugName()
		Stunlock.Fmod.FmodEventGuid event = this.Event

		System.String string = System.String.Format("Sound ({0})", "Sound ({0})") //(String format, Object arg0)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundEventBuilder
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


