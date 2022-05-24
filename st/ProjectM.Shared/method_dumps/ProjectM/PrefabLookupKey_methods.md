Type: PrefabLookupKey


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabLookupKey
	static ProjectM.PrefabLookupKey Create(ProjectM.PrefabGUID prefabGUID)
		ulong local1 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		prefabGUID.GuidHash = il2cppMethodInfo
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabLookupKey
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		System.Type componentType = this.ComponentType

		if (componentType != 0)

		    System.Int32 hashCode = componentType.GetHashCode()
		endif
        
		System.Int64 local4 =  * 31
		local4 += componentType
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabLookupKey
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.PrefabLookupKey>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabLookupKey
	System.Boolean Equals(ProjectM.PrefabLookupKey other)

		[instruction error - managed method being called is null]

		if (Type == 0)
		    return Type
		endif
        
		System.Type componentType = this.ComponentType

		System.Boolean boolean = componentType.Equals()
		return boolean


