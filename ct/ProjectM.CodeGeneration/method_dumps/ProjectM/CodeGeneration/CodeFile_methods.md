Type: CodeFile


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	static ProjectM.CodeGeneration.CodeFile FromTemplate(System.String targetPath, ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, System.String subTemplateId, ProjectM.CodeGeneration.CodeTemplateData templateData)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = sourceTemplate.Instansiate(subTemplateId, templateData) //(String subTemplateId, CodeTemplateData templateData)
		ProjectM.CodeGeneration.CodeFile codeFile = new ProjectM.CodeGeneration.CodeFile()

		codeFile..ctor()
		codeFile._TargetPath = targetPath
		codeFile._CodeTemplate = codeTemplate
		return codeFile
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	static ProjectM.CodeGeneration.CodeFile FromTemplateFile(System.String targetPath, System.String templatePath, ProjectM.CodeGeneration.CodeTemplateData templateData)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromFile(templatePath, templateData) //(String templatePath, CodeTemplateData templateData)
		ProjectM.CodeGeneration.CodeFile codeFile = new ProjectM.CodeGeneration.CodeFile()

		codeFile..ctor()
		codeFile._TargetPath = targetPath
		codeFile._CodeTemplate = codeTemplate
		return codeFile



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	static ProjectM.CodeGeneration.CodeFile FromTemplateText(System.String targetPath, System.String templateText, ProjectM.CodeGeneration.CodeTemplateData templateData)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(templateText, templateData) //(String baseText, CodeTemplateData templateData)
		ProjectM.CodeGeneration.CodeFile codeFile = new ProjectM.CodeGeneration.CodeFile()

		codeFile..ctor()
		codeFile._TargetPath = targetPath
		codeFile._CodeTemplate = codeTemplate
		return codeFile



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	static ProjectM.CodeGeneration.CodeFile FromCodeFile(System.String targetPath, ProjectM.CodeGeneration.CodeTemplateData templateData)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromFile(targetPath, templateData) //(String templatePath, CodeTemplateData templateData)
		ProjectM.CodeGeneration.CodeFile codeFile = new ProjectM.CodeGeneration.CodeFile()

		codeFile..ctor()
		codeFile._TargetPath = targetPath
		codeFile._CodeTemplate = codeTemplate
		return codeFile



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	System.Void .ctor(System.String targetPath, ProjectM.CodeGeneration.CodeTemplate codeTemplate)

		base..ctor()
		this._TargetPath = targetPath
		this._CodeTemplate = codeTemplate



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	System.Void Save()

		System.String string = this.ToString()
		System.String _TargetPath = this._TargetPath

		System.IO.File.WriteAllText(_TargetPath, string) //(String path, String contents)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	System.String ToString()
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate

		_CodeTemplate.RecalculateMasking()
		return constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeSegment TemplateSegment(System.String templateName)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeSegment codeSegment = new ProjectM.CodeGeneration.CodeSegment()

		codeSegment..ctor(none) //(Indent indent)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeSegment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeBlock TemplateBlock(System.String templateName, System.String blockHeader, ProjectM.CodeGeneration.BlockType blockType)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate
		System.Int32 local5 = blockType.value__
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeBlock codeBlock = new ProjectM.CodeGeneration.CodeBlock()

		codeBlock..ctor()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeBlock
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeDetect Detect(System.String id)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate

		ProjectM.CodeGeneration.CodeDetect codeDetect = _CodeTemplate.Detect(id) //(String id)
		return codeDetect
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeInject Inject(System.String id)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate
		System.String _BaseText = _CodeTemplate._BaseText

		ProjectM.CodeGeneration.CodeInject codeInject = ProjectM.CodeGeneration.CodeInject.Find(_BaseText, id) //(String baseText, String id)
		ProjectM.CodeGeneration.Indent indent = codeInject.Indent
		ProjectM.CodeGeneration.Indent indent2 = _CodeTemplate.Indent
		indent2 += indent
		codeInject.Indent = codeInject
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts
		throw new System.NullReferenceException()
		return codeInject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeUsings InjectUsings(System.String baseUsingsId, System.String additionalUsingsId)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate

		ProjectM.CodeGeneration.CodeDetect codeDetect = _CodeTemplate.Detect(baseUsingsId) //(String id)
		System.String _BaseText = _CodeTemplate._BaseText

		ProjectM.CodeGeneration.CodeInject codeInject = ProjectM.CodeGeneration.CodeInject.Find(_BaseText, additionalUsingsId) //(String baseText, String id)

		if (codeInject != 0)
		    ProjectM.CodeGeneration.CodeUsings codeUsings = new ProjectM.CodeGeneration.CodeUsings()

		    codeUsings..ctor(codeDetect, codeInject) //(CodeDetect baseUsings, CodeInject additionalUsings)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts
		    throw new System.NullReferenceException()
		    return codeUsings
		    throw new System.NullReferenceException()
		endif
        

		System.String string = System.String.Concat("CodeInject not found with ID ", additionalUsingsId) //(String str0, String str1)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeFields Fields(System.String id)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate
		System.String template = ProjectM.CodeGeneration.CodeFields.Template
		ulong local4 = 0

		System.String string = template.Replace("{ID}", id) //(String oldValue, String newValue)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeFields codeFields = new ProjectM.CodeGeneration.CodeFields()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField>()

		list..ctor()
		codeFields._Elements = list
		ulong local9 = 0
		codeFields.RowBreaksBetweenElements = 1

		codeFields.FieldGetter(local9, id, local4) //(String typeName, String fieldName, Object& val)
		codeFields.Indent = none
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts
		throw new System.NullReferenceException()
		return codeFields
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	ProjectM.CodeGeneration.CodeTemplateList TemplateList(System.String subTemplateId)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate

		ProjectM.CodeGeneration.CodeTemplateList codeTemplateList = _CodeTemplate.TemplateList(subTemplateId) //(String subTemplateId)
		return codeTemplateList
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFile
	System.Void TemplateText(System.String templateName, System.String text)
		ProjectM.CodeGeneration.CodeTemplate _CodeTemplate = this._CodeTemplate
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = _CodeTemplate._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()
		ulong local9 = 0

		codeText.FieldGetter(local9, "}", local4) //(String typeName, String fieldName, Object& val)
		codeText.Text = text
		codeText.Indent = none

		_TemplateParts.set_Item(string, codeText) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()


