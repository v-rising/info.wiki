Type: CodeSegment


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void .ctor(ProjectM.CodeGeneration.Indent indent)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart>()

		list..ctor()
		this._Rows = list

		base..ctor()
		this.Indent = indent
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	ProjectM.CodeGeneration.CodeBlock SubBlock(System.String header, ProjectM.CodeGeneration.BlockType blockType)
		System.Int32 local3 = blockType.value__
		ProjectM.CodeGeneration.CodeBlock codeBlock = new ProjectM.CodeGeneration.CodeBlock()

		codeBlock..ctor()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		ulong local9 = 0

		codeGenCommandWrapper.FieldGetter(local9, header, local3) //(String typeName, String fieldName, Object& val)
		codeGenCommandWrapper.Command = 1

		_Rows.Add(codeGenCommandWrapper) //(T item)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows

		_Rows2.Add(codeBlock) //(T item)
		return codeBlock
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	ProjectM.CodeGeneration.CodeSegment SubSegment(System.Boolean newLine)
		ProjectM.CodeGeneration.Indent indent = this.Indent
		ProjectM.CodeGeneration.CodeSegment codeSegment = new ProjectM.CodeGeneration.CodeSegment()

		codeSegment..ctor(indent) //(Indent indent)

		if (newLine != False)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		    ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		    codeGenCommandWrapper..ctor()
		    codeGenCommandWrapper.Command = 1

		    _Rows.Add(codeGenCommandWrapper) //(T item)
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows

		_Rows2.Add(codeSegment) //(T item)
		return codeSegment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, ProjectM.CodeGeneration.CodeTemplateData templateData, System.Boolean newLine)
		System.String _BaseText = sourceTemplate._BaseText
		ulong local5 = 0

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(_BaseText, templateData) //(String baseText, CodeTemplateData templateData)
		ProjectM.CodeGeneration.Indent indent = codeTemplate.Indent
		ProjectM.CodeGeneration.Indent indent2 = this.Indent
		indent2 += indent
		codeTemplate.Indent = codeTemplate

		if (newLine != False)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		    ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		    ulong local11 = 0

		    codeGenCommandWrapper.FieldGetter(local11, local5, newLine) //(String typeName, String fieldName, Object& val)
		    codeGenCommandWrapper.Command = 1

		    _Rows.Add(codeGenCommandWrapper) //(T item)
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows

		_Rows2.Add(codeTemplate) //(T item)
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, System.String subTemplateId, ProjectM.CodeGeneration.CodeTemplateData templateData, System.Boolean newLine)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = sourceTemplate.Instansiate(subTemplateId, templateData) //(String subTemplateId, CodeTemplateData templateData)
		ProjectM.CodeGeneration.Indent indent = codeTemplate.Indent
		ProjectM.CodeGeneration.Indent indent2 = this.Indent
		indent2 += indent
		codeTemplate.Indent = codeTemplate

		if ( != 0)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		    ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		    ulong local11 = 0

		    codeGenCommandWrapper.SetValue(local11, templateData) //(Object component, Object value)
		    codeGenCommandWrapper.Command = 1

		    _Rows.Add(codeGenCommandWrapper) //(T item)
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows

		_Rows2.Add(codeTemplate) //(T item)
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void Text(System.String text)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()

		codeText..ctor()
		codeText.Text = text
		codeText.Indent = none

		_Rows.Add(codeText) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void NewLine()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		codeGenCommandWrapper..ctor()
		codeGenCommandWrapper.Command = 0

		_Rows.Add(codeGenCommandWrapper) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void NewLineIfNotEmpty()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		codeGenCommandWrapper..ctor()
		codeGenCommandWrapper.Command = 1

		_Rows.Add(codeGenCommandWrapper) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void Row(System.String row)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		codeGenCommandWrapper..ctor()
		codeGenCommandWrapper.Command = 1

		_Rows.Add(codeGenCommandWrapper) //(T item)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows
		ProjectM.CodeGeneration.Indent indent = this.Indent
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()

		codeText..ctor()
		codeText.Text = row
		codeText.Indent = indent

		_Rows2.Add(codeText) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.Void Reset()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows

		_Rows.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeSegment
	System.String ToString()
		ulong local1 = 0
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		System.Int32 32 = 32

		while (local1 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Rows._items
		     local6 = _items[]

		    ProjectM.CodeGeneration.CodeHelper.Append()
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows
		    local1 += 1
		     += 8
		endwhile
        
		return local2
		throw new System.NullReferenceException()


