Type: CodeDetect


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeDetect
	System.Void .ctor(System.String id, System.String currentContents, System.String indentedContents, System.String currentFullContents, ProjectM.CodeGeneration.Indent indent)
		ulong local6 = 0

		base.FieldGetter(local6, currentContents, indentedContents) //(String typeName, String fieldName, Object& val)
		this.ID = id
		this.Contents = currentContents
		this.IndentedContents = indentedContents
		this.FullContents = 0
		this.Indent = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeDetect
	static ProjectM.CodeGeneration.CodeDetect Find(System.String baseText, System.String id)
		ulong local2 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeDetect.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeDetect.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    ProjectM.CodeGeneration.CodeDetect codeDetect = new ProjectM.CodeGeneration.CodeDetect()
		    ulong local11 = 0

		    codeDetect.FieldGetter(local11, id, baseText) //(String typeName, String fieldName, Object& val)
		    codeDetect.ID = id
		    codeDetect.Contents = local2
		    codeDetect.IndentedContents = local2
		    codeDetect.FullContents = local2
		    codeDetect.Indent = local2
		    return codeDetect
		endif
        
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeDetect
	System.String ToString()
		System.String fullContents = this.FullContents
		return fullContents



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeDetect
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeDetect.HeaderTemplate = "// #CodeGen Detect Start [{ID}]"
		 += 8
		ProjectM.CodeGeneration.CodeDetect.HeaderTemplate = "// #CodeGen Detect End [{ID}]"


