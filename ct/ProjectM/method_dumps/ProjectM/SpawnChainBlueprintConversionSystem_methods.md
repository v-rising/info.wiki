Type: SpawnChainBlueprintConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainBlueprintConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.SpawnChainAuthoring, ProjectM.BlueprintDataComponent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainBlueprintConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainBlueprintConversionSystem
	System.Void <OnUpdate>b__0_0(ProjectM.SpawnChainAuthoring spawnChainAuthoring, ProjectM.BlueprintDataComponent blueprintData)
		ulong local3 = 0

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(spawnChainAuthoring) //(Component component)

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		ProjectM.SpawnChainData/SpawnChainConstants componentData = .GetComponentData<ProjectM.SpawnChainData/SpawnChainConstants>(primaryEntity) //(Entity entity)

		ProjectM.SpawnChainBlobAsset value = .Value

		ProjectM.SpawnChainBlobAsset value2 = .Value
		System.Int32 mainElementIndex = value2.MainElementIndex

		ProjectM.SpawnChainBlobAsset/ChainElement item = value.Item
		ProjectM.PrefabGUID prefabType = item.PrefabType

		Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		System.Int32 local16 = prefabType.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.SpawnChainData/SpawnChainBlueprint>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainBlueprintConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


