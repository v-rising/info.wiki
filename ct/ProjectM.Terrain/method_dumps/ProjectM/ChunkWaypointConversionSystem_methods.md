Type: ChunkWaypointConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointConversionSystem
	System.Void ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes(ProjectM.StaticTransformIndexConversion transformIndexingConversion)

		transformIndexingConversion.RegisterTransformLookupType<ProjectM.ChunkWaypointAuthoring>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointConversionSystem
	System.Void OnUpdate()
		ProjectM.ChunkWaypointConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.ChunkWaypointConversionSystem/<>c__DisplayClass1_0()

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
		    ulong local18 = 0

		    ProjectM.ApplicationConversionTarget applicationConversionTarget = ProjectM.ConversionSettingsSystem.ApplicationConversionTarget
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = enumeratorInstance.gameObjectLookup
		    UnityEngine.GameObject terrain = gameObjectLookup.Terrain
		    ulong local23 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(terrain, local23) //(Object x, Object y)

		    if (boolean == False)

		        Unity.Entities.EntityQueryBuilder entities = .Entities
		        System.Int32 112 = 112
		          = entities.
		          = entities.
		          = entities.
		          = entities.

		        ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        .ForEach<ProjectM.ChunkWaypointAuthoring, ProjectM.PrefabGuidComponent>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointConversionSystem
	static System.Void AddWaypoint(Unity.Entities.EntityManager dstEntityManager, ProjectM.PrefabGUID prefabGuid, UnityEngine.Transform transform, Unity.Entities.Entity targetEntity, ProjectM.StaticTransformIndex transformIndex)
		System.Int32 local5 = prefabGuid.GuidHash

		System.Boolean boolean = .HasComponent<ProjectM.ChunkWaypointMetadata>(targetEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    UnityEngine.Quaternion rotation = .rotation

		    [instruction error - managed method being called is null]

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		    Unity.Mathematics.float4 float4 = float4x4.c1

		    System.Boolean boolean2 = .AddComponentData<ProjectM.ChunkWaypointMetadata>()
		else

		    UnityEngine.Debug.LogError("There may only exist one WorldPortal per chunk with the current implementation due to technical limitations!") //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


