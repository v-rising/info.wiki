Type: DisableShowOnlyInPreviewSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.DisableShowOnlyInPreviewSystem_Client
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Tiles.DisabledTileModel>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreview>()
		local1[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.DisableShowOnlyInPreviewSystem_Client
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'DisabledTileModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local12 = 0

		local12..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		local12.AddComponent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.DisableShowOnlyInPreviewSystem_Client
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.DisableShowOnlyInPreviewSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		return


