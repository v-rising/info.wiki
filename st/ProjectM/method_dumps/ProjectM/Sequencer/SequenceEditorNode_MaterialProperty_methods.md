Type: SequenceEditorNode_MaterialProperty


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Int32 get_CurrentVersion()
		return 3



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.Sequencer.MaterialPropertyTypeEnum get_MaterialPropertyType()
		ProjectM.Sequencer.MaterialPropertyTypeEnum _MaterialPropertyType = this._MaterialPropertyType
		return _MaterialPropertyType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_MaterialPropertyType(ProjectM.Sequencer.MaterialPropertyTypeEnum value)
		this._MaterialPropertyType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.Sequencer.BlackboardParameterValue get_FloatValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_FloatValue(ProjectM.Sequencer.BlackboardParameterValue value)
		this._FloatValue = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.Sequencer.BlackboardParameterValue get_Float4Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_Float4Value(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Float4Value = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.Sequencer.BlackboardParameterValue get_Target()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_Target(ProjectM.Sequencer.BlackboardParameterValue value)
		this._Target = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Boolean get_UseCustomProperty()
		System.Boolean _UseCustomProperty = this._UseCustomProperty
		return _UseCustomProperty



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_UseCustomProperty(System.Boolean value)
		this._UseCustomProperty = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.String get_CustomPropertyName()
		System.String _CustomPropertyName = this._CustomPropertyName
		return _CustomPropertyName



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_CustomPropertyName(System.String value)
		this._CustomPropertyName = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.Sequencer.SupportedDotsProperty get_Property()
		ProjectM.Sequencer.SupportedDotsProperty _Property = this._Property
		return _Property



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_Property(ProjectM.Sequencer.SupportedDotsProperty value)
		this._Property = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	ProjectM.RendererTagMask get_RendererTagMask()
		ProjectM.RendererTagMask _RendererTagMask = this._RendererTagMask
		return _RendererTagMask



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_RendererTagMask(ProjectM.RendererTagMask value)
		this._RendererTagMask = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.String get_IconClass()
		return "node-material-property-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Int32 get_Importance()
		System.Int32 _Importance = this._Importance
		return _Importance



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void set_Importance(System.Int32 value)
		this._Importance = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Single GetDuration()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)
		this._UseCustomProperty = True
		System.String _ParameterName = this._ParameterName
		this._CustomPropertyName = _ParameterName

		if (this._UseCustomProperty != False)
		    System.String _CustomPropertyName = this._CustomPropertyName

		    [instruction error - managed method being called is null]

		    if ("_BlinkColor" != 0)
		        this._UseCustomProperty = False
		        this._Property = 0
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty
	System.Void .ctor()
		this._ParameterName = ""

		base..ctor()
		return


