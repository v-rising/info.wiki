Type: SubSceneSpawnChainPrefabConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem
	System.Void ProjectM.IRegisterStaticTransformsCustom.RegisterStaticTransformObjects(System.Collections.Generic.List`1<UnityEngine.GameObject> staticTransformObjects)
		ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.staticTransformObjects = staticTransformObjects

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.ChunkPortalAuthoring>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		System.Int32 112 = 112
		  = entityQueryBuilder.
		  = entityQueryBuilder.

		..ctor(enumeratorInstance, {'<ProjectM.IRegisterStaticTransformsCustom.RegisterStaticTransformObjects>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.RandomizedSpawnChainAuthoring, ProjectM.PrefabGuidComponent>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		  = entities2.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder2 = .WithNone<ProjectM.ChunkPortalAuthoring>()
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<ProjectM.IRegisterStaticTransformsCustom.RegisterStaticTransformObjects>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.SpawnChainAuthoring, ProjectM.PrefabGuidComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem
	System.Void OnUpdate()
		ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.SubSceneSpawnChainPrefabConversionSystem/<>c__DisplayClass1_0()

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

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.ChunkPortalAuthoring>()
		        System.Int32 112 = 112
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.
		          = entityQueryBuilder.

		        ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        .ForEach<ProjectM.RandomizedSpawnChainAuthoring, ProjectM.PrefabGuidComponent>()

		        Unity.Entities.EntityQueryBuilder entities2 = .Entities
		          = entities2.
		          = entities2.
		          = entities2.
		          = entities2.

		        Unity.Entities.EntityQueryBuilder entityQueryBuilder2 = .WithNone<ProjectM.ChunkPortalAuthoring>()
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.
		          = entityQueryBuilder2.
		        System.Int32 112 = 112

		        ..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        .ForEach<ProjectM.SpawnChainAuthoring, ProjectM.PrefabGuidComponent>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneSpawnChainPrefabConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


