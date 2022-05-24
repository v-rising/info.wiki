Type: SubSceneNetworkedPrefabConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem
	System.Void ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes(ProjectM.StaticTransformIndexConversion transformIndexingConversion)

		transformIndexingConversion.RegisterTransformLookupType<ProjectM.Network.NetworkedComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem
	System.Void OnUpdate()
		ProjectM.SubSceneNetworkedPrefabConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.SubSceneNetworkedPrefabConversionSystem/<>c__DisplayClass1_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		enumeratorInstance.gameObjectLookup = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.StaticTransformIndexConversion existingSystem2 = world2.GetExistingSystem<ProjectM.StaticTransformIndexConversion>()
		enumeratorInstance.transformIndexingConversion = existingSystem2

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		Unity.Entities.World world3 = .World

		System.Boolean isConversionWorld = ProjectM.WorldUtility.IsConversionWorld(world3) //(World world)

		if (isConversionWorld != False)
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = enumeratorInstance.gameObjectLookup
		    UnityEngine.GameObject terrain = gameObjectLookup.Terrain
		    ulong local21 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(terrain, local21) //(Object x, Object y)

		    if (boolean == False)

		        Unity.Entities.EntityQueryBuilder entities = .Entities
		          = entities.
		          = entities.
		          = entities.
		          = entities.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.NetherSpawnPositionAuthoring>()
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder2 = .WithNone<ProjectM.ChunkWaypointAuthoring>()
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder3 = .WithNone<ProjectM.ChunkPortalAuthoring>()
		          = entityQueryBuilder3.
		          = entityQueryBuilder3.
		          = entityQueryBuilder3.
		          = entityQueryBuilder3.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder4 = .WithNone<ProjectM.SpawnChainAuthoring>()
		          = entityQueryBuilder4.
		        System.Int32 112 = 112
		          = entityQueryBuilder4.
		          = entityQueryBuilder4.
		          = entityQueryBuilder4.

		        ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        .ForEach<ProjectM.Network.NetworkedComponent, ProjectM.PrefabGuidComponent>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


