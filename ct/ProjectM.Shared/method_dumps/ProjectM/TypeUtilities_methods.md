Type: TypeUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.TypeUtilities
	static System.Boolean IsNumbericType(System.Object obj)

		System.Type type = obj.GetType()

		System.TypeCode typeCode = System.Type.GetTypeCode(type) //(Type type)
		return typeCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TypeUtilities
	static System.Boolean IsNumbericType(System.Type type)

		System.TypeCode typeCode = System.Type.GetTypeCode(type) //(Type type)
		return typeCode


