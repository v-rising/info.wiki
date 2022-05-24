Type: CodeTemplateData


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateData
	System.Void TemplateText(System.String templateId, System.String text)
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> templatedData = this.TemplatedData

		System.String string = System.String.Concat("{", templateId, "}") //(String str0, String str1, String str2)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()
		ulong local8 = 0

		codeText.FieldGetter(local8, "}", local3) //(String typeName, String fieldName, Object& val)
		codeText.Text = text
		codeText.Indent = none

		templatedData.set_Item(string, codeText) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateData
	ProjectM.CodeGeneration.CodeTemplateData CreateBranch()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.CodeGeneration.CodeTemplateData codeTemplateData = new ProjectM.CodeGeneration.CodeTemplateData()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart>()

		dictionary..ctor()
		codeTemplateData.TemplatedData = dictionary

		codeTemplateData.Dispose()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> templatedData = this.TemplatedData

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> templatedData2 = codeTemplateData.TemplatedData
		    throw new System.NullReferenceException()
		endif
        

		.Dispose()

		if (local14 != 0)
            goto INSN_18452BD9A
        endif
		return codeTemplateData
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18452BD9A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateData
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart>()

		dictionary..ctor()
		this.TemplatedData = dictionary

		base..ctor()
		return


