Type: CodeTemplateSource


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	static ProjectM.CodeGeneration.CodeTemplateSource FromFile(System.String templatePath)

		System.Boolean boolean = System.IO.File.Exists(templatePath) //(String path)

		if (boolean != False)

		    System.String string = System.IO.File.ReadAllText(templatePath) //(String path)
		    ProjectM.CodeGeneration.CodeTemplateSource codeTemplateSource = new ProjectM.CodeGeneration.CodeTemplateSource()

		    codeTemplateSource..ctor()
		    codeTemplateSource._BaseText = string
		    return codeTemplateSource
		endif
        

		System.String string2 = System.String.Concat("CodeTemplate.FromFile - File not found: ", templatePath) //(String str0, String str1)
		System.IO.FileNotFoundException fileNotFoundException = new System.IO.FileNotFoundException()

		fileNotFoundException..ctor(string2, templatePath) //(String message, String fileName)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	static ProjectM.CodeGeneration.CodeTemplateSource FromText(System.String baseText)
		ProjectM.CodeGeneration.CodeTemplateSource codeTemplateSource = new ProjectM.CodeGeneration.CodeTemplateSource()

		codeTemplateSource..ctor()
		codeTemplateSource._BaseText = baseText
		return codeTemplateSource



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	static System.Boolean TryFindSubTemplate(System.String baseText, System.String subTemplateId, System.String& subTemplate, ProjectM.CodeGeneration.Indent& indent)
		ulong local4 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeTemplateSource.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeTemplateSource.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    subTemplate. = local4
		    return True
		endif
        
		subTemplate. = local4
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	System.Void .ctor(System.String baseText)

		base..ctor()
		this._BaseText = baseText



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	ProjectM.CodeGeneration.CodeTemplate Instansiate(ProjectM.CodeGeneration.CodeTemplateData templateData)
		System.String _BaseText = this._BaseText

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(_BaseText, templateData) //(String baseText, CodeTemplateData templateData)
		return codeTemplate



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	ProjectM.CodeGeneration.CodeTemplate Instansiate(System.String subTemplateId, ProjectM.CodeGeneration.CodeTemplateData templateData)
		System.String _BaseText = this._BaseText
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None

		[instruction error - managed method being called is null]

		if (_BaseText == 0)
		    ulong local6 = 0
		    System.String headerTemplate = ProjectM.CodeGeneration.CodeTemplateSource.HeaderTemplate
		    System.String footerTemplate = ProjectM.CodeGeneration.CodeTemplateSource.FooterTemplate

		    System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		    if (boolean != False)
		    else
		        ulong local14 = 0
		    endif
            

		    if (local14 == 0)
                goto INSN_185E70533
            endif
		endif
        

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(_BaseText, templateData) //(String baseText, CodeTemplateData templateData)
		codeTemplate.Indent = none
		return codeTemplate
		throw new System.NullReferenceException()

		INSN_185E70533:

		System.String string = System.String.Concat("Failed to find sub template '", subTemplateId, "' in template of text ", _BaseText) //(String str0, String str1, String str2, String str3)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateSource
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeTemplateSource.HeaderTemplate = "// #CodeGen Template Start [{ID}]"
		 += 8
		ProjectM.CodeGeneration.CodeTemplateSource.HeaderTemplate = "// #CodeGen Template End [{ID}]"


