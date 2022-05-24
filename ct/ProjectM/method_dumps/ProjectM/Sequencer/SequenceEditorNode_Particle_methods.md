Type: SequenceEditorNode_Particle


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Int32 get_CurrentVersion()
		return 5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	ProjectM.Sequencer.BlackboardParameterValue get_Position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_Position(ProjectM.Sequencer.BlackboardParameterValue value)
		this. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	ProjectM.Sequencer.BlackboardParameterValue get_Rotation()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_Rotation(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Rotation = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	UnityEngine.ParticleSystem get_ParticleSystem()
		UnityEngine.ParticleSystem _ParticleSystem = this._ParticleSystem
		return _ParticleSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_ParticleSystem(UnityEngine.ParticleSystem value)
		this._ParticleSystem = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	ProjectM.Sequencer.BlackboardParameterValue get_Scale()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_Scale(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Scale = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	ProjectM.Sequencer.BlackboardParameterValue get_OutputEntity()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_OutputEntity(ProjectM.Sequencer.BlackboardParameterValue value)
		this._OutputEntity = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> get_VisualEffectParameters()
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> _VisualEffectParameters = this._VisualEffectParameters
		return _VisualEffectParameters



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_VisualEffectParameters(System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> value)
		this._VisualEffectParameters = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter> get_ParticleParameters()
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter> _ParticleParameters = this._ParticleParameters
		return _ParticleParameters



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_ParticleParameters(System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter> value)
		this._ParticleParameters = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter> get_LineRendererParameters()
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter> _LineRendererParameters = this._LineRendererParameters
		return _LineRendererParameters



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_LineRendererParameters(System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter> value)
		this._LineRendererParameters = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Boolean get_HideOutsideVision()
		System.Boolean _HideOutsideVision = this._HideOutsideVision
		return _HideOutsideVision



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void set_HideOutsideVision(System.Boolean value)
		this._HideOutsideVision = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.String get_ExtendedName()
		UnityEngine.ParticleSystem _ParticleSystem = this._ParticleSystem
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ParticleSystem, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.ParticleSystem _ParticleSystem2 = this._ParticleSystem

		    UnityEngine.GameObject gameObject = _ParticleSystem2.gameObject

		    System.String name = gameObject.name
		    return name
		endif
        
		System.String _Name = this._Name
		return _Name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.String get_IconClass()
		return "node-particle-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		System.Boolean boolean = _Sequence.BlackboardParameterExists()

		if (boolean != False)
		    UnityEngine.ParticleSystem _ParticleSystem = this._ParticleSystem
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_ParticleSystem, local7) //(Object x, Object y)
		    System.Boolean local10 = boolean2 != False
		    boolean2 = local10
		    return boolean2
		endif
        
		return 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)
		ulong local4 = 0

		if (previousVersion < 1)

		    .Float1Value = 1
		    this._Scale = local4
		endif
        

		if (previousVersion >= 4)
            goto INSN_18365D461
        endif
		UnityEngine.ParticleSystem _ParticleSystem = this._ParticleSystem
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ParticleSystem, local9) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18365D459
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this._Scale = local4

		INSN_18365D459:

		INSN_18365D461:

		if (previousVersion >= 5)
            goto INSN_18365D4C2
        endif
		System.Single _Duration = this._Duration
		ulong local19 = 0

		.Float1Value = _Duration
		this._DurationParameter = local4

		INSN_18365D4C2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Particle
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		this._Scale = local4
		this._Duration = 1
		this._HideOutsideVision = True
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>()

		list..ctor()
		this._VisualEffectParameters = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_ParticleParameter>()

		list2..ctor()
		this._ParticleParameters = list2
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter> list3 = new System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter>()

		list3..ctor()
		this._LineRendererParameters = list3

		base..ctor()
		return


