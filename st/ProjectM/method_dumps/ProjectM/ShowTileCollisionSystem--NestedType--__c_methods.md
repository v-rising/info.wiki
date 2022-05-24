Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<>c
	static System.Void .cctor()
		ProjectM.ShowTileCollisionSystem/<>c enumeratorInstance = new ProjectM.ShowTileCollisionSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.ShowTileCollisionSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<>c
	System.String <OnUpdateDrawGridSystem>b__4_0(System.Enum f)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapCollisionFlags' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String name = System.Enum.GetName(typeFromHandle, f) //(Type enumType, Object value)
		return name


