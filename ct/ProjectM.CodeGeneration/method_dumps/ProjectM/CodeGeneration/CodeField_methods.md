Type: CodeField


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	System.String ToString()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> _Attributes = this._Attributes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_185E6BF8B
        endif

		if (this.AttributesOnSameRow == False)
            goto INSN_185E6BF1F
        endif

		System.String string = local2.ToString()

		System.String string2 = System.String.Concat("", string, " ") //(String str0, String str1, String str2)

		INSN_185E6BF1F:
		  = string2.
		  = .

		System.String string3 = System.String.Concat(string2, string2, " ") //(String str0, String str1, String str2)

		INSN_185E6BF8B:
		ulong local15 = 0

		.Dispose()

		if (local14 != 0)
            goto INSN_185E6C011
        endif

		System.String string4 = ProjectM.CodeGeneration.Code.Field()

		System.String string5 = System.String.Concat(string3, string4) //(String str0, String str1)
		return string5
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185E6C011:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.String[] parameters)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle.Name

		System.String string = System.String.Join(", ", parameters) //(String separator, String[] value)

		ProjectM.CodeGeneration.CodeAttribute codeAttribute = this.AddAttribute(name, string) //(String attributeType, String parameters)
		return codeAttribute
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.String parameters)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle.Name

		ProjectM.CodeGeneration.CodeAttribute codeAttribute = this.AddAttribute(name, parameters) //(String attributeType, String parameters)
		return codeAttribute
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.Type attributeType, System.String[] parameters)

		System.String name = attributeType.Name

		System.String string = System.String.Join(", ", parameters) //(String separator, String[] value)

		ProjectM.CodeGeneration.CodeAttribute codeAttribute = this.AddAttribute(name, string) //(String attributeType, String parameters)
		return codeAttribute
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.Type attributeType, System.String parameters)

		System.String name = attributeType.Name

		ProjectM.CodeGeneration.CodeAttribute codeAttribute = this.AddAttribute(name, parameters) //(String attributeType, String parameters)
		return codeAttribute
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.String attributeType, System.String[] parameters)

		System.String string = System.String.Join(", ", parameters) //(String separator, String[] value)

		ProjectM.CodeGeneration.CodeAttribute codeAttribute = this.AddAttribute(attributeType, string) //(String attributeType, String parameters)
		return codeAttribute



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	ProjectM.CodeGeneration.CodeAttribute AddAttribute(System.String attributeType, System.String parameters)
		ProjectM.CodeGeneration.CodeAttribute codeAttribute = new ProjectM.CodeGeneration.CodeAttribute()

		codeAttribute..ctor()
		codeAttribute.Type = attributeType
		codeAttribute.Parameters = parameters
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> _Attributes = this._Attributes

		_Attributes.Add(codeAttribute) //(T item)
		return codeAttribute
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> list = new System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute>()

		list..ctor()
		this._Attributes = list

		base..ctor()
		return


