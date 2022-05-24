Type: SequenceEditorNode_MaterialChange


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	ProjectM.Sequencer.BlackboardParameterValue get_OutputEntity()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_OutputEntity(ProjectM.Sequencer.BlackboardParameterValue value)
		this._OutputEntity = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	UnityEngine.Material get_Material()
		UnityEngine.Material _Material = this._Material
		return _Material



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_Material(UnityEngine.Material value)
		this._Material = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	ProjectM.RendererTagMask get_RendererTagMask()
		ProjectM.RendererTagMask _RendererTagMask = this._RendererTagMask
		return _RendererTagMask



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_RendererTagMask(ProjectM.RendererTagMask value)
		this._RendererTagMask = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Int32 get_Importance()
		System.Int32 _Importance = this._Importance
		return _Importance



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_Importance(System.Int32 value)
		this._Importance = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Boolean get_AdditionalMaterial()
		System.Boolean _AdditionalMaterial = this._AdditionalMaterial
		return _AdditionalMaterial



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_AdditionalMaterial(System.Boolean value)
		this._AdditionalMaterial = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Boolean get_CopyNormalMap()
		System.Boolean _CopyNormalMap = this._CopyNormalMap
		return _CopyNormalMap



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_CopyNormalMap(System.Boolean value)
		this._CopyNormalMap = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Boolean get_CopyBaseMap()
		System.Boolean _CopyBaseMap = this._CopyBaseMap
		return _CopyBaseMap



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_CopyBaseMap(System.Boolean value)
		this._CopyBaseMap = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	UnityEngine.Rendering.ShadowCastingMode get_ShadowCastingMode()
		UnityEngine.Rendering.ShadowCastingMode _ShadowCastingMode = this._ShadowCastingMode
		return _ShadowCastingMode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void set_ShadowCastingMode(UnityEngine.Rendering.ShadowCastingMode value)
		this._ShadowCastingMode = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.String get_IconClass()
		string local1 = this._AdditionalMaterial == False ? "node-material-change-icon" : "node-additional-material-icon"
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ProjectM.Sequencer.BlackboardParameterValue _OutputEntity = this._OutputEntity
		ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		System.Boolean boolean = _Sequence.TryGetBlackboardParameter()

		if (boolean != False)

		    if ( != 1)
		        return 1
		    endif
            
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialChange
	System.Void .ctor()
		this._ShadowCastingMode = 1

		base..ctor()
		return


