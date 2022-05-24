Type: CodeTemplate


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	static ProjectM.CodeGeneration.CodeTemplate FromFile(System.String templatePath, ProjectM.CodeGeneration.CodeTemplateData templateData)

		System.Boolean boolean = System.IO.File.Exists(templatePath) //(String path)

		if (boolean != False)

		    System.String string = System.IO.File.ReadAllText(templatePath) //(String path)
		    ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		    ProjectM.CodeGeneration.CodeTemplate codeTemplate = new ProjectM.CodeGeneration.CodeTemplate()

		    codeTemplate..ctor(string, none, templateData) //(String baseText, Indent indent, CodeTemplateData templateData)
		    return codeTemplate
		endif
        

		System.String string2 = System.String.Concat("CodeTemplate.FromFile - File not found: ", templatePath) //(String str0, String str1)
		System.IO.FileNotFoundException fileNotFoundException = new System.IO.FileNotFoundException()

		fileNotFoundException..ctor(string2, templatePath) //(String message, String fileName)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	static ProjectM.CodeGeneration.CodeTemplate FromText(System.String baseText, ProjectM.CodeGeneration.CodeTemplateData templateData)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeTemplate codeTemplate = new ProjectM.CodeGeneration.CodeTemplate()

		codeTemplate..ctor(baseText, none, templateData) //(String baseText, Indent indent, CodeTemplateData templateData)
		return codeTemplate



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	System.Void .ctor(System.String baseText, ProjectM.CodeGeneration.Indent indent, ProjectM.CodeGeneration.CodeTemplateData templateData)
		ulong local5 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart>()

		dictionary..ctor()
		this._TemplateParts = dictionary

		this.Dispose()
		this._BaseText = baseText
		this.Indent = indent

		if (templateData != 0)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> templatedData = templateData.TemplatedData

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts
		        throw new System.NullReferenceException()
		    endif
            

		    .Dispose()

		    if (local16 != 0)
                goto INSN_185E71E17
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_185E71E17:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeSegment TemplateSegment(System.String templateName)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeSegment codeSegment = new ProjectM.CodeGeneration.CodeSegment()

		codeSegment..ctor(none) //(Indent indent)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeSegment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeBlock TemplateBlock(System.String templateName, System.String blockHeader, ProjectM.CodeGeneration.BlockType blockType)
		System.Int32 local4 = blockType.value__
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeBlock codeBlock = new ProjectM.CodeGeneration.CodeBlock()

		codeBlock..ctor()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeBlock
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeDetect Detect(System.String id)
		System.String _BaseText = this._BaseText
		ulong local3 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeDetect.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeDetect.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    ProjectM.CodeGeneration.CodeDetect codeDetect = new ProjectM.CodeGeneration.CodeDetect()
		    ulong local12 = 0

		    codeDetect.FieldGetter(local12, id, _BaseText) //(String typeName, String fieldName, Object& val)
		    codeDetect.ID = id
		    codeDetect.Contents = local3
		    codeDetect.IndentedContents = local3
		    codeDetect.FullContents = local3
		    codeDetect.Indent = local3
		endif
        
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeInject Inject(System.String id)
		System.String _BaseText = this._BaseText

		ProjectM.CodeGeneration.CodeInject codeInject = ProjectM.CodeGeneration.CodeInject.Find(_BaseText, id) //(String baseText, String id)
		ProjectM.CodeGeneration.Indent indent = codeInject.Indent
		ProjectM.CodeGeneration.Indent indent2 = this.Indent
		indent2 += indent
		codeInject.Indent = codeInject
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts
		throw new System.NullReferenceException()
		return codeInject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeUsings InjectUsings(System.String baseUsingsId, System.String additionalUsingsId)

		ProjectM.CodeGeneration.CodeDetect codeDetect = this.Detect(baseUsingsId) //(String id)
		System.String _BaseText = this._BaseText

		ProjectM.CodeGeneration.CodeInject codeInject = ProjectM.CodeGeneration.CodeInject.Find(_BaseText, additionalUsingsId) //(String baseText, String id)

		if (codeInject != 0)
		    ProjectM.CodeGeneration.CodeUsings codeUsings = new ProjectM.CodeGeneration.CodeUsings()

		    codeUsings..ctor(codeDetect, codeInject) //(CodeDetect baseUsings, CodeInject additionalUsings)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts
		    throw new System.NullReferenceException()
		    return codeUsings
		endif
        

		System.String string = System.String.Concat("CodeInject not found with ID ", additionalUsingsId) //(String str0, String str1)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeFields Fields(System.String id)
		System.String template = ProjectM.CodeGeneration.CodeFields.Template
		ulong local3 = 0

		System.String string = template.Replace("{ID}", id) //(String oldValue, String newValue)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeFields codeFields = new ProjectM.CodeGeneration.CodeFields()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField>()

		list..ctor()
		codeFields._Elements = list
		ulong local8 = 0
		codeFields.RowBreaksBetweenElements = 1

		codeFields.FieldGetter(local8, id, local3) //(String typeName, String fieldName, Object& val)
		codeFields.Indent = none
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts
		throw new System.NullReferenceException()
		return codeFields
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeTemplateList TemplateList(System.String subTemplateId)
		System.String _BaseText = this._BaseText
		ulong local3 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeTemplateList.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeTemplateList.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    ProjectM.CodeGeneration.CodeTemplateList codeTemplateList = new ProjectM.CodeGeneration.CodeTemplateList()
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate>()

		    list..ctor()
		    codeTemplateList._Elements = list
		    ulong local13 = 0
		    codeTemplateList.RowBreaksBetweenElements = 1

		    codeTemplateList.FieldGetter(local13, subTemplateId, _BaseText) //(String typeName, String fieldName, Object& val)
		    codeTemplateList.<OriginalFullContents>k__BackingField = local3
		    codeTemplateList.<OriginalInnerContents>k__BackingField = local3
		    codeTemplateList.Indent = local3
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts
		    throw new System.NullReferenceException()
		    return codeTemplateList
		endif
        

		System.String string = System.String.Concat()
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, System.String replaceId, ProjectM.CodeGeneration.CodeTemplateData templateData)
		System.String _BaseText = sourceTemplate._BaseText

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(_BaseText, templateData) //(String baseText, CodeTemplateData templateData)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.String string = System.String.Concat("{", replaceId, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	ProjectM.CodeGeneration.CodeTemplate SubTemplate(ProjectM.CodeGeneration.CodeTemplateSource sourceTemplate, System.String replaceId, System.String subTemplateId, ProjectM.CodeGeneration.CodeTemplateData templateData)

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = sourceTemplate.Instansiate()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.String string = System.String.Concat("{", replaceId, "}") //(String str0, String str1, String str2)
		throw new System.NullReferenceException()
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	System.Void TemplateText(System.String templateName, System.String text)
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.String string = System.String.Concat("{", templateName, "}") //(String str0, String str1, String str2)
		ProjectM.CodeGeneration.Indent none = ProjectM.CodeGeneration.Indent.None
		ProjectM.CodeGeneration.CodeText codeText = new ProjectM.CodeGeneration.CodeText()
		ulong local8 = 0

		codeText.FieldGetter(local8, "}", local3) //(String typeName, String fieldName, Object& val)
		codeText.Text = text
		codeText.Indent = none

		_TemplateParts.set_Item(string, codeText) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	System.String ToString()
		ulong local2 = 0
		ulong local3 = 0
		System.String _BaseText = this._BaseText
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.CodeGeneration.ICodePart> _TemplateParts = this._TemplateParts

		System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart>> list = System.Linq.Enumerable.ToList<System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart>>(_TemplateParts) //(IEnumerable`1 source)
		System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart>> <>9__16_0 = ProjectM.CodeGeneration.CodeTemplate/<>c.<>9__16_0

		if (<>9__16_0 == 0)
		    ProjectM.CodeGeneration.CodeTemplate/<>c <>c = ProjectM.CodeGeneration.CodeTemplate/<>c.<>9
		    System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart>> comparison = new System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart>>()

		    comparison..ctor(<>c, {'<ToString>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.CodeGeneration.CodeTemplate/<>c.<>9 = comparison
		endif
        

		list.Sort(<>9__16_0) //(Comparison`1 comparison)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_185E71BA0
        endif
		  = boolean.

		[instruction error - managed method being called is null]

		if (local3 < _BaseText.m_stringLength)

		    System.Int32 int32 = _BaseText.IndexOf()

		    if (int32 != -1)
		        int32 -= local3

		        System.Char chars = _BaseText.Chars

		        if (chars == constant44)
                    goto INSN_185E71B7C
                endif
		        ulong local19 = 0

		        System.Char chars2 = _BaseText.Chars
		        int32 -= local3
		          = .
		        local19 += local3

		        System.String string = _BaseText.Remove(int32, local19) //(Int32 startIndex, Int32 count)

		        System.String string2 = .IndentText()

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string2) //(String value)

		        if (isNullOrEmpty != False)
                    goto INSN_185E71B83
                endif

		        System.String string3 = string.Insert(int32, string2) //(Int32 startIndex, String value)
		    endwhile
            
		    goto INSN_185E71C13
            
		    string2 += 1

		    INSN_185E71B83:

		    System.String string4 = ProjectM.CodeGeneration.CodeTemplate.RemoveNewLineBefore(string3, int32) //(String fullCode, Int32 currentIndex)

		    INSN_185E71BA0:

		    .Dispose()

		    if (local31 != 0)
                goto INSN_185E71C1E
            endif
		     += 24

		    System.String string5 = .IndentText(string4) //(String baseText)
		    return string5
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_185E71C13:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_185E71C1E:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate
	static System.String RemoveNewLineBefore(System.String fullCode, System.Int32 currentIndex)

		System.String string = fullCode.Remove(currentIndex) //(Int32 startIndex)

		System.Boolean boolean = string.EndsWith("
        ") //(String value)

		if (boolean == False)

		    System.Boolean boolean2 = string.EndsWith("
            ") //(String value)

		    if (boolean2 == False)
		        return fullCode
		    endif
            
		    System.Int32 local9 = currentIndex - 1
		    System.Int32 1 = 1

		    System.String string2 = fullCode.Remove(local9, 1) //(Int32 startIndex, Int32 count)
		    return string2
		endif
        
		System.Int32 2 = 2
		throw new System.NullReferenceException()


