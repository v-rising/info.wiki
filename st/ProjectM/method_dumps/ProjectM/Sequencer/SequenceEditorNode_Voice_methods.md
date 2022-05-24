Type: SequenceEditorNode_Voice


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.Int32 get_CurrentVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	ProjectM.Sequencer.BlackboardParameterValue get_Position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	ProjectM.VoiceOverType get_VoiceOverType()
		ProjectM.VoiceOverType _VoiceOverType = this._VoiceOverType
		return _VoiceOverType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.String get_ExtendedName()
		ProjectM.VoiceOverType _VoiceOverType = this._VoiceOverType
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_VoiceOverType, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.VoiceOverType _VoiceOverType2 = this._VoiceOverType

		    System.String name = _VoiceOverType2.name
		else
		endif
        
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		System.Boolean boolean2 = _Sequence.TryGetBlackboardParameter()

		if (boolean2 == False)
            goto INSN_184CBA68C
        endif
		  = local2.

		System.String string = System.String.Concat()

		INSN_184CBA68C:
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ProjectM.VoiceOverType _VoiceOverType = this._VoiceOverType
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_VoiceOverType, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		    System.Boolean boolean2 = _Sequence.TryGetBlackboardParameter()

		    if (boolean2 != False)

		        if ( == 10)
		            ulong local10 = 0
		            return local10
		        endif
                
		        return 1
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.String get_IconClass()
		return "node-voice-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)

		if (previousVersion < 1)
		    System.Single _Duration = this._Duration
		    ulong local4 = 0

		    .Float1Value = _Duration
		    this._DurationParameter = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Voice
	System.Void .ctor()

		base..ctor()
		return


