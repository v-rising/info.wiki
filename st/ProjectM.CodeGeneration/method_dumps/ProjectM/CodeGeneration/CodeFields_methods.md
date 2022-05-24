Type: CodeFields


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	static System.String GetTemplate(System.String id)
		System.String template = ProjectM.CodeGeneration.CodeFields.Template

		System.String string = template.Replace("{ID}", id) //(String oldValue, String newValue)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	System.Void .ctor(ProjectM.CodeGeneration.Indent indent)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField>()

		list..ctor()
		this._Elements = list
		this.RowBreaksBetweenElements = 1

		base..ctor()
		this.Indent = indent
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New()
		ProjectM.CodeGeneration.CodeField codeField = new ProjectM.CodeGeneration.CodeField()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute>()

		list..ctor()
		codeField._Attributes = list

		codeField..ctor()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> _Elements = this._Elements

		_Elements.Add(codeField) //(T item)
		return codeField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(System.Type fieldType, System.String fieldName, System.String defaultValue)

		System.String name = fieldType.Name
		ulong local6 = 0

		ProjectM.CodeGeneration.CodeField codeField = this.New(local6, name, fieldName, defaultValue) //(Accessor accessor, String fieldType, String fieldName, String defaultValue)
		return codeField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(System.String fieldType, System.String fieldName, System.String defaultValue)
		ulong local5 = 0

		ProjectM.CodeGeneration.CodeField codeField = this.New(local5, fieldType, fieldName, defaultValue) //(Accessor accessor, String fieldType, String fieldName, String defaultValue)
		return codeField



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(System.String fieldName, System.String defaultValue)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		ulong local6 = 0

		ProjectM.CodeGeneration.CodeField codeField = this.New(local6, typeFromHandle, fieldName, defaultValue) //(Accessor accessor, Type fieldType, String fieldName, String defaultValue)
		return codeField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(ProjectM.CodeGeneration.Accessor accessor, System.Type fieldType, System.String fieldName, System.String defaultValue)
		System.Int32 local5 = accessor.value__

		System.String niceName = ProjectM.CodeGeneration.CodeHelper.GetNiceName(fieldType) //(Type type)

		ProjectM.CodeGeneration.CodeField codeField = this.New()
		return codeField



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(ProjectM.CodeGeneration.Accessor accessor, System.String fieldName, System.String defaultValue)
		System.Int32 local4 = accessor.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CodeGeneration.CodeField codeField = this.New()
		return codeField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	ProjectM.CodeGeneration.CodeField New(ProjectM.CodeGeneration.Accessor accessor, System.String fieldType, System.String fieldName, System.String defaultValue)
		System.Int32 local5 = accessor.value__
		ProjectM.CodeGeneration.CodeField codeField = new ProjectM.CodeGeneration.CodeField()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute>()

		list..ctor()
		codeField._Attributes = list
		ulong local8 = 0

		codeField.FieldGetter(local8, fieldType, fieldName) //(String typeName, String fieldName, Object& val)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> _Elements = this._Elements

		_Elements.Add(codeField) //(T item)
		codeField.Type = fieldType
		codeField.Accessors = local5
		codeField.Name = fieldName
		codeField.DefaultValue = 0
		return codeField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		if (this.MakeRegion != False)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append("#region Fields") //(String value)
		      = .

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append()
		endif
        
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> _Elements = this._Elements
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 32 = 32

		while (local9 < )
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Elements._items
		     local12 = _items[]

		    System.String string = local12.ToString()

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string) //(String value)
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeField> _Elements2 = this._Elements
		    System.Int32 _size = _Elements2._size

		    if (local8 != _size)
		        ulong local18 = 0

		        if (this.RowBreaksBetweenElements > local18)
		              = .

		            System.Text.StringBuilder stringBuilder5 = stringBuilder.Append()
		            local18 += 1
		        endif
                
		        local8 += 1
		         += 8
		        local9 = local8
		    endwhile
            

		    if (this.MakeRegion == False)
                goto INSN_184528A8B
            endif
		      = .

		    System.Text.StringBuilder stringBuilder6 = stringBuilder.Append()

		    System.Text.StringBuilder stringBuilder7 = stringBuilder.Append("#endregion Fields") //(String value)

		    INSN_184528A8B:

		    System.String string2 = .IndentText("") //(String baseText)

		    System.Text.StringBuilder stringBuilder8 = stringBuilder.Append(string2) //(String value)

		    stringBuilder.GetObjectData()
		    return constant50
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeFields
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeFields.Template = "// #CodeGen Fields [{ID}]"


