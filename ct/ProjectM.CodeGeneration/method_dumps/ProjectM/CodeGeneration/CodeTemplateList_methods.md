Type: CodeTemplateList


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.String get_OriginalFullContents()
		System.String OriginalFullContents = this.<OriginalFullContents>k__BackingField
		return OriginalFullContents



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.Void set_OriginalFullContents(System.String value)
		this.<OriginalFullContents>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.String get_OriginalInnerContents()
		System.String OriginalInnerContents = this.<OriginalInnerContents>k__BackingField
		return OriginalInnerContents



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.Void set_OriginalInnerContents(System.String value)
		this.<OriginalInnerContents>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.Void .ctor(System.String fullTemplate, System.String innerTemplate, ProjectM.CodeGeneration.Indent indent)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate>()

		list..ctor()
		this._Elements = list
		ulong local5 = 0
		this.RowBreaksBetweenElements = 1

		base.FieldGetter(local5, innerTemplate, indent) //(String typeName, String fieldName, Object& val)
		this.<OriginalFullContents>k__BackingField = fullTemplate
		this.<OriginalInnerContents>k__BackingField = innerTemplate
		this.Indent = indent
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	ProjectM.CodeGeneration.CodeTemplate New(ProjectM.CodeGeneration.CodeTemplateData templateData)
		System.String OriginalInnerContents = this.<OriginalInnerContents>k__BackingField

		ProjectM.CodeGeneration.CodeTemplate codeTemplate = ProjectM.CodeGeneration.CodeTemplate.FromText(OriginalInnerContents, templateData) //(String baseText, CodeTemplateData templateData)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> _Elements = this._Elements

		_Elements.Add(codeTemplate) //(T item)
		return codeTemplate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.Void Remove(ProjectM.CodeGeneration.CodeTemplate template)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> _Elements = this._Elements

		System.Boolean boolean = _Elements.Remove(template) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	static ProjectM.CodeGeneration.CodeTemplateList Find(System.String baseText, System.String templateListId)
		ulong local2 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeTemplateList.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeTemplateList.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    ProjectM.CodeGeneration.CodeTemplateList codeTemplateList = new ProjectM.CodeGeneration.CodeTemplateList()
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate>()

		    list..ctor()
		    codeTemplateList._Elements = list
		    ulong local12 = 0
		    codeTemplateList.RowBreaksBetweenElements = 1

		    codeTemplateList.FieldGetter(local12, templateListId, baseText) //(String typeName, String fieldName, Object& val)
		    codeTemplateList.<OriginalFullContents>k__BackingField = local2
		    codeTemplateList.<OriginalInnerContents>k__BackingField = local2
		    codeTemplateList.Indent = local2
		    return codeTemplateList
		endif
        
		ulong local13 = 0
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	System.String ToString()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> _Elements = this._Elements

		if ( != 0)
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> _Elements2 = this._Elements
		    ulong local5 = 0
		    System.Int32 32 = 32

		    while (local5 < )
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _Elements2._items
		         local8 = _items[]

		        System.String string = local8.ToString()

		        System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)
		        System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeTemplate> _Elements3 = this._Elements
		        System.Int32 _size = _Elements3._size

		        if (local5 != _size)

		            if (this.RowBreaksBetweenElements > local5)
		                  = .

		                System.Text.StringBuilder stringBuilder3 = stringBuilder.Append()
		                local5 += 1
		            endif
                    
		            local5 += 1
		             += 8
		        endwhile
                

		        if (this.RowBreaksAfterFinalElement <= local5)
                    goto INSN_185E7002B
                endif
		          = .

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.Append()
		        local5 += 1

		        INSN_185E7002B:

		        System.String string2 = stringBuilder.ToString()

		        System.String string3 = .IndentText(string2) //(String baseText)
		        return string3
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplateList
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeTemplateList.HeaderTemplate = "// #CodeGen TemplateList Start [{ID}]"
		 += 8
		ProjectM.CodeGeneration.CodeTemplateList.HeaderTemplate = "// #CodeGen TemplateList End [{ID}]"


