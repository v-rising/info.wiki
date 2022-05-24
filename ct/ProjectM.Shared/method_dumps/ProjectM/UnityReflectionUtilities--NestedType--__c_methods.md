Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities/<>c
	static System.Void .cctor()
		ProjectM.UnityReflectionUtilities/<>c enumeratorInstance = new ProjectM.UnityReflectionUtilities/<>c()

		enumeratorInstance..ctor()
		ProjectM.UnityReflectionUtilities/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities/<>c
	System.Boolean <TryGetEnumerableType>b__3_0(System.Type t)

		System.Boolean isGenericType = t.IsGenericType

		if (isGenericType == False)
		    return isGenericType
		endif
        

		System.Type genericTypeDefinition = t.GetGenericTypeDefinition()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IEnumerable`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = genericTypeDefinition.Equals(typeFromHandle) //(Object obj)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities/<>c
	System.Type <TryGetEnumerableType>b__3_1(System.Type t)

		System.Type[] genericArguments = t.GetGenericArguments()
		System.Type local3 = genericArguments[0]
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities/<>c
	System.Boolean <TryGetEnumerableType>b__3_2(System.Type t)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IEnumerable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = t.Equals(typeFromHandle) //(Object obj)
		return boolean


