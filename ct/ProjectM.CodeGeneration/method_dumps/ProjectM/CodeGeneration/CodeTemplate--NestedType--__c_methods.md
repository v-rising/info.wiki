Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate/<>c
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeTemplate/<>c enumeratorInstance = new ProjectM.CodeGeneration.CodeTemplate/<>c()

		enumeratorInstance..ctor()
		ProjectM.CodeGeneration.CodeTemplate/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeTemplate/<>c
	System.Int32 <ToString>b__16_0(System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart> a, System.Collections.Generic.KeyValuePair`2<System.String,ProjectM.CodeGeneration.ICodePart> b)

		System.String string = .Trim()

		System.Boolean boolean = string.StartsWith("// #CodeGen") //(String value)
		ulong local8 = 0

		System.String string2 = .Trim()

		System.Boolean boolean2 = string2.StartsWith("// #CodeGen") //(String value)

		System.Int32 int32 = .CompareTo(local8) //(Int32 value)
		return int32
		throw new System.NullReferenceException()


