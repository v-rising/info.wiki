Type: CodeField


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeField
	System.String ToString()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.CodeAttribute> _Attributes = this._Attributes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (this.AttributesOnSameRow != False)

		        System.String string = local2.ToString()

		        System.String string2 = System.String.Concat("", string, " ") //(String str0, String str1, String str2)
		    endif
            

		    System.String string3 = local2.ToString()
		      = .

		    System.String string4 = System.String.Concat()
		endif
        
		ulong local16 = 0

		.Dispose()

		if (local15 != 0)
            goto INSN_1845283E1
        endif

		System.String string5 = ProjectM.CodeGeneration.Code.Field()

		System.String string6 = System.String.Concat(local4, string5) //(String str0, String str1)
		return string6
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1845283E1:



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


