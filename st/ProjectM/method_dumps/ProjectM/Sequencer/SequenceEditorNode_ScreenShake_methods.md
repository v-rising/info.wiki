Type: SequenceEditorNode_ScreenShake


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_Force()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_Force(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Force = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_SideForce()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_SideForce(ProjectM.Sequencer.BlackboardParameterValue value)
		this._SideForce = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_Direction()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_Direction(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Direction = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_Position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_Position(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Position = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_MinRange()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_MinRange(ProjectM.Sequencer.BlackboardParameterValue value)
		this._MinRange = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_MaxRange()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_MaxRange(ProjectM.Sequencer.BlackboardParameterValue value)
		this._MaxRange = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Target = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ScreenShakeComponent get_ScreenShakeSettings()
		ScreenShakeComponent _ScreenShakeSettings = this._ScreenShakeSettings
		return _ScreenShakeSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_ScreenShakeSettings(ScreenShakeComponent value)
		this._ScreenShakeSettings = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	ProjectM.ScreenShakeSpaceEnum get_ShakeSpace()
		ProjectM.ScreenShakeSpaceEnum _ShakeSpace = this._ShakeSpace
		return _ShakeSpace



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void set_ShakeSpace(ProjectM.ScreenShakeSpaceEnum value)
		this._ShakeSpace = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.String get_IconClass()
		return "node-screen-shake-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)

		if (previousVersion < 1)
		    System.Single _Duration = this._Duration
		    ulong local4 = 0

		    .Float1Value = _Duration
		    this._DurationParameter = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_ScreenShake
	System.Void .ctor()
		this._Duration = 0.5

		this.Float1Value = 0.20000000298023224
		this._Force = 

		.Float1Value = 0.20000000298023224
		this._SideForce = 

		.Float1Value = 1
		this._MinRange = 
		ulong local10 = 0

		.Float1Value = 1
		this._MaxRange = 

		base..ctor()
		return


