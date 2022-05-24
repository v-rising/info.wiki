Type: SequenceEditorNode_FullscreenEffect


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.BlackboardParameterValue get_ImportanceParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_ImportanceParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Target = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.BlackboardParameterValue get_Weight()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_Weight(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Weight = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.BlackboardParameterValue get_FadeInTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_FadeInTime(ProjectM.Sequencer.BlackboardParameterValue value)
		this._FadeInTime = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.BlackboardParameterValue get_FadeOutTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_FadeOutTime(ProjectM.Sequencer.BlackboardParameterValue value)
		this._FadeOutTime = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	UnityEngine.Rendering.VolumeProfile get_VolumeProfile()
		UnityEngine.Rendering.VolumeProfile _VolumeProfile = this._VolumeProfile
		return _VolumeProfile



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_VolumeProfile(UnityEngine.Rendering.VolumeProfile value)
		this._VolumeProfile = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.FullscreenEffectTypeEnum get_FullscreenEffectType()
		ProjectM.Sequencer.FullscreenEffectTypeEnum _FullscreenEffectType = this._FullscreenEffectType
		return _FullscreenEffectType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void set_FullscreenEffectType(ProjectM.Sequencer.FullscreenEffectTypeEnum value)
		this._FullscreenEffectType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Boolean get_HasVolumeProfile()
		UnityEngine.Rendering.VolumeProfile _VolumeProfile = this._VolumeProfile
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_VolumeProfile, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.String get_IconClass()
		return "node-fullscreen-effect-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.String get_ExtendedName()
		UnityEngine.Rendering.VolumeProfile _VolumeProfile = this._VolumeProfile
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_VolumeProfile, local3) //(Object x, Object y)

		if (boolean == False)
		    System.String _Name = this._Name
		    return _Name
		endif
        
		UnityEngine.Rendering.VolumeProfile _VolumeProfile2 = this._VolumeProfile

		System.String name = _VolumeProfile2.name
		return name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	ProjectM.Sequencer.NodeStatus GetNodeStatus()

		if (this._FullscreenEffectType == 0)
		    ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		    System.Boolean boolean = _Sequence.BlackboardParameterExists()

		    if (boolean == False)
		        return 1
		    endif
            
		    ulong local5 = 0
		    return local5
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FullscreenEffect
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		this._ImportanceParameter = local2
		ulong local6 = 0

		.Float1Value = 1
		this._Weight = local2

		base..ctor()
		return


