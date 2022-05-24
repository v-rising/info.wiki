Type: SequenceEditorNode_Delay


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	System.String get_IconClass()
		return "node-delay-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		System.Boolean boolean = _Sequence.BlackboardParameterExists()

		if (boolean == False)

		    [instruction error - managed method being called is null]
		    ulong local6 = 0

		    if (boolean == False)
		        return 1
		    endif
            
		    ulong local7 = 0
		    return local7
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Delay
	System.Void .ctor()

		base..ctor()
		return


