Type: SequenceEditorNode_Sound


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Int32 get_CurrentVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_Position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Position(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Position = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	Stunlock.Fmod.FmodEvent get_Event()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Event(Stunlock.Fmod.FmodEvent value)
		this._Event = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.SoundPlayModeEnum get_SoundPlayMode()
		ProjectM.Sequencer.SoundPlayModeEnum _SoundPlayMode = this._SoundPlayMode
		return _SoundPlayMode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_SoundPlayMode(ProjectM.Sequencer.SoundPlayModeEnum value)
		this._SoundPlayMode = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter> get_Parameters()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter> _Parameters = this._Parameters
		return _Parameters



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Parameters(System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter> value)
		this._Parameters = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_CueOnStop()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_CueOnStop(ProjectM.Sequencer.BlackboardParameterValue value)
		this._CueOnStopParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_ForceStopOnDestroy()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_ForceStopOnDestroy(ProjectM.Sequencer.BlackboardParameterValue value)
		this._ForceStopOnDestroyParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_Volume()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Volume(ProjectM.Sequencer.BlackboardParameterValue value)
		this._VolumeParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_Pitch()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_Pitch(ProjectM.Sequencer.BlackboardParameterValue value)
		this._PitchParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_MinDistanceParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_MinDistanceParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this._MinDistanceParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.BlackboardParameterValue get_MaxDistanceParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void set_MaxDistanceParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this._MaxDistanceParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.String get_ExtendedName()
		Stunlock.Fmod.FmodEvent _Event = this._Event

		[instruction error - managed method being called is null]

		if (Char[] == 0)
		    System.String eventPath = this._Event.EventPath

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(eventPath) //(String value)

		    if (isNullOrEmpty == False)
		        System.String eventPath2 = this._Event.EventPath
		        System.Char[] local7 = new System.Char[1]
		        local7[0] = 47

		        System.String[] stringArray = eventPath2.Split(local7) //(Char[] separator)

		        System.String string = System.Linq.Enumerable.LastOrDefault<System.String>(stringArray) //(IEnumerable`1 source)
		        return string
		    endif
            
		    System.String _Name = this._Name
		    return _Name
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.String get_IconClass()

		if (constant1 == 0)
		endif
        
		return "node-sound-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		System.Boolean boolean = _Sequence.BlackboardParameterExists()

		if (boolean == False)

		    [instruction error - managed method being called is null]
		    ulong local6 = 0

		    if (local6 > )
		        return 2
		    endif
            
		    Stunlock.Fmod.FmodEvent _Event = this._Event

		    [instruction error - managed method being called is null]
		    System.Boolean local10 = boolean != False
		    boolean = local10
		    return boolean
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Sound
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceSoundNodeParameter>()

		list..ctor()
		this._Parameters = list
		ulong local5 = 0

		.BoolValue = local5
		this._CueOnStopParameter = 
		ulong local9 = 0

		.BoolValue = local9
		this._ForceStopOnDestroyParameter = 
		ulong local13 = 0

		.Float1Value = local13
		this._VolumeParameter = 
		ulong local17 = 0

		.Float1Value = local17
		this._PitchParameter = 
		ulong local21 = 0

		.Float1Value = local21
		this._MinDistanceParameter = 
		ulong local23 = 0
		ulong local25 = 0

		.Float1Value = local25
		this._MaxDistanceParameter = 

		base..ctor()
		return


