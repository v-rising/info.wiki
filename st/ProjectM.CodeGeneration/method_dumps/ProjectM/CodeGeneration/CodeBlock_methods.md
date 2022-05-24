Type: CodeBlock


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void .ctor(ProjectM.CodeGeneration.Indent indent, System.String header, ProjectM.CodeGeneration.BlockType blockType)
		System.Int32 local4 = blockType.value__
		ulong local5 = 0

		base.FieldGetter(local5, header, blockType) //(String typeName, String fieldName, Object& val)
		this.Header = header
		this.Indent = indent
		this.BlockType = local4
		local6 += indent
		ProjectM.CodeGeneration.CodeSegment codeSegment = new ProjectM.CodeGeneration.CodeSegment()

		codeSegment..ctor()
		this.Body = codeSegment



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	ProjectM.CodeGeneration.CodeBlock SubBlock(System.String header, ProjectM.CodeGeneration.BlockType blockType)
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.Int32 local4 = blockType.value__
		ProjectM.CodeGeneration.CodeBlock codeBlock = new ProjectM.CodeGeneration.CodeBlock()

		codeBlock..ctor()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		ulong local10 = 0

		codeGenCommandWrapper.FieldGetter(local10, header, local4) //(String typeName, String fieldName, Object& val)
		codeGenCommandWrapper.Command = 1

		_Rows.Add(codeGenCommandWrapper) //(T item)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = body._Rows

		_Rows2.Add(codeBlock) //(T item)
		return codeBlock
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	ProjectM.CodeGeneration.CodeSegment SubSegment(System.Boolean newLine)
		ProjectM.CodeGeneration.CodeSegment body = this.Body

		ProjectM.CodeGeneration.CodeSegment codeSegment = body.SubSegment(newLine) //(Boolean newLine)
		return codeSegment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, ProjectM.CodeGeneration.CodeTemplateData templateData, System.Boolean newLine)
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.String _BaseText = sourceTemplate._BaseText
		ulong local6 = 0

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(_BaseText, templateData) //(String baseText, CodeTemplateData templateData)
		ProjectM.CodeGeneration.Indent indent = codeTemplate.Indent
		ProjectM.CodeGeneration.Indent indent2 = body.Indent
		indent2 += indent
		codeTemplate.Indent = codeTemplate

		if (newLine != False)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		    ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		    ulong local12 = 0

		    codeGenCommandWrapper.FieldGetter(local12, local6, newLine) //(String typeName, String fieldName, Object& val)
		    codeGenCommandWrapper.Command = 1

		    _Rows.Add(codeGenCommandWrapper) //(T item)
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = body._Rows

		_Rows2.Add(codeTemplate) //(T item)
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, System.String subTemplateId, ProjectM.CodeGeneration.CodeTemplateData templateData, System.Boolean newLine)
		ProjectM.CodeGeneration.CodeSegment body = this.Body

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = sourceTemplate.Instansiate(subTemplateId, templateData) //(String subTemplateId, CodeTemplateData templateData)
		ProjectM.CodeGeneration.Indent indent = codeTemplate.Indent
		ProjectM.CodeGeneration.Indent indent2 = body.Indent
		indent2 += indent
		codeTemplate.Indent = codeTemplate

		if ( != 0)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		    ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()
		    ulong local12 = 0

		    codeGenCommandWrapper.SetValue(local12, templateData) //(Object component, Object value)
		    codeGenCommandWrapper.Command = 1

		    _Rows.Add(codeGenCommandWrapper) //(T item)
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = body._Rows

		_Rows2.Add(codeTemplate) //(T item)
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void Text(System.String text)
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()

		codeText..ctor()
		codeText.Text = text
		codeText.Indent = none

		_Rows.Add(codeText) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void NewLine()
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		codeGenCommandWrapper..ctor()
		codeGenCommandWrapper.Command = 0

		_Rows.Add(codeGenCommandWrapper) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void NewLineIfNotEmpty()
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows
		ProjectM.CodeGeneration.CodeGenCommandWrapper codeGenCommandWrapper = new ProjectM.CodeGeneration.CodeGenCommandWrapper()

		codeGenCommandWrapper..ctor()
		codeGenCommandWrapper.Command = 1

		_Rows.Add(codeGenCommandWrapper) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void Row(System.String row)
		ProjectM.CodeGeneration.CodeSegment body = this.Body

		body.Row(row) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.Void Reset()
		ProjectM.CodeGeneration.CodeSegment body = this.Body
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = body._Rows

		_Rows.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeBlock
	System.String ToString()

		System.String string = .PadLeft()
		System.String header = this.Header

		System.String string2 = ProjectM.CodeGeneration.CodeHelper.AddEndlIfNotEmpty(header) //(String text)
		ProjectM.CodeGeneration.CodeSegment body = this.Body

		System.String string3 = body.ToString()

		[instruction error - managed method being called is null]

		if (string3 != 0)
		    System.Char[] local12 = new System.Char[1]
		    local12[0] = 10

		    System.String[] stringArray = string3.Split()
		    System.Boolean local15 = stringArray.Length > 1
		endif
        
		ProjectM.CodeGeneration.BlockType blockType = this.BlockType
		ulong local17 = 0

		if (blockType != 1)
            goto INSN_184527AFC
        endif

		INSN_184527AFC:

		if (string3 != 0)
            goto INSN_184527B26
        endif
		ulong local18 = 0

		System.String string4 = System.String.Concat("", string, string2) //(String str0, String str1, String str2)

		INSN_184527B26:

		if (local17 == 0)
            goto INSN_184527B76
        endif
		  = .

		System.String string5 = System.String.Concat(string4, string, "{", local18) //(String str0, String str1, String str2, String str3)

		INSN_184527B76:

		System.String string6 = System.String.Concat(string5, string3) //(String str0, String str1)

		if (local17 == 0)
            goto INSN_184527BD7
        endif
		  = .

		System.String string7 = System.String.Concat(string6, string3, string, "}") //(String str0, String str1, String str2, String str3)

		INSN_184527BD7:
		return string7
		throw new System.NullReferenceException()


