Type: FlowEventBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBuilder
	System.Void ConvertNodeIndexes(System.Int32& nodeIndex, System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> events)
		Stunlock.Sequencer.SequencerEventBuilder[] children = this.Children
		this.ChildStartIndex = constant5
		System.Int32 length = children.Length
		ulong local5 = 0
		ulong local6 = 0
		this.ChildCount = length
		System.Int32 length2 = children.Length

		if (local6 < length2)
		    Stunlock.Sequencer.SequencerEventBuilder sequencerEventBuilder = children[local5]

		    events.Add(sequencerEventBuilder) //(T item)
		    nodeIndex.m_value = local5
		    local5 += 1
		    sequencerEventBuilder.NodeIndex = constant9
		endif
        
		Stunlock.Sequencer.SequencerEventBuilder[] children2 = this.Children
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 length3 = children2.Length

		if (local11 >= length3)
            goto INSN_1848F95FE
        endif
		Stunlock.Sequencer.SequencerEventBuilder sequencerEventBuilder2 = children2[local10]

		if (sequencerEventBuilder2 == 0)
            goto INSN_1848F95F8
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local14 = 0

		if (sequencerEventBuilder2 == 0)
            goto INSN_1848F95F8
        endif

		sequencerEventBuilder2.ConvertNodeIndexes(nodeIndex, events) //(Int32& nodeIndex, List`1 events)

		INSN_1848F95F8:
		local10 += 1

		INSN_1848F95FE:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		Stunlock.Sequencer.ConditionBuilder[] conditions = this.Conditions
		ulong local8 = 0

		while (local8 < conditions.Length)
		    System.Int64 local9 = local8 * 56
		     += local9

		    Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		    Stunlock.Sequencer.ConditionBuilder[] conditions2 = this.Conditions
		     += local9

		    Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		    Stunlock.Sequencer.ConditionBuilder[] conditions3 = this.Conditions
		    local8 += 1
		endwhile
        
		Stunlock.Sequencer.SequencerEventBuilder[] children = this.Children
		System.Int32 length = children.Length

		if (local8 >= length)
            goto INSN_1848F9762
        endif
		Stunlock.Sequencer.SequencerEventBuilder sequencerEventBuilder = children[local8]

		sequencerEventBuilder.Convert()
		local8 += 1

		INSN_1848F9762:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBuilder
	Stunlock.Sequencer.NodeTypeEnum GetNodeType()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBuilder
	System.String GetDebugName()
		Stunlock.Sequencer.FlowTypeEnum flowType = this.FlowType
		Stunlock.Sequencer.PlayModeEnum playMode = this.PlayMode

		System.String string = System.String.Format("Flow ({0} - {1})", flowType, flowType) //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBuilder
	System.Void .ctor()
		this.Conditions = Empty

		base..ctor()
		return


