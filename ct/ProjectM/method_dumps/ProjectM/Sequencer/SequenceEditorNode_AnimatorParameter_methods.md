Type: SequenceEditorNode_AnimatorParameter


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.BlackboardParameterValue get_Importance()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_Importance(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Importance = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.String get_ParameterName()
		System.String _ParameterName = this._ParameterName
		return _ParameterName



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_ParameterName(System.String value)
		this._ParameterName = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.AnimatorParameterTypeEnum get_ParameterType()
		ProjectM.Sequencer.AnimatorParameterTypeEnum _ParameterType = this._ParameterType
		return _ParameterType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_ParameterType(ProjectM.Sequencer.AnimatorParameterTypeEnum value)
		this._ParameterType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.BlackboardParameterValue get_ParameterFloat()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_ParameterFloat(ProjectM.Sequencer.BlackboardParameterValue value)
		this._ParameterFloat = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.BlackboardParameterValue get_ParameterInt()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_ParameterInt(ProjectM.Sequencer.BlackboardParameterValue value)
		this._ParameterInt = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.BlackboardParameterValue get_ParameterBool()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_ParameterBool(ProjectM.Sequencer.BlackboardParameterValue value)
		this._ParameterBool = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Hybrid.HybridModelAnimationComponent get_PreviewPrefab()
		ProjectM.Hybrid.HybridModelAnimationComponent _PreviewPrefab = this._PreviewPrefab
		return _PreviewPrefab



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void set_PreviewPrefab(ProjectM.Hybrid.HybridModelAnimationComponent value)
		this._PreviewPrefab = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.String get_IconClass()
		return "node-animator-parameter-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.String get_ExtendedName()
		System.String _ParameterName = this._ParameterName

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_ParameterName) //(String value)

		if (isNullOrEmpty == False)
		    ProjectM.Sequencer.AnimatorParameterTypeEnum _ParameterType = this._ParameterType
		    System.String _ParameterName2 = this._ParameterName

		    System.String string = System.String.Format("Animator [{0}] ( {1} )", _ParameterType, _ParameterName2) //(String format, Object arg0, Object arg1)
		    return string
		endif
        
		System.String _Name = this._Name
		return _Name



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		System.String _ParameterName = this._ParameterName

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_ParameterName) //(String value)
		System.Boolean local5 = isNullOrEmpty != False
		isNullOrEmpty = local5
		return isNullOrEmpty



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_AnimatorParameter
	System.Void .ctor()

		base..ctor()
		return


