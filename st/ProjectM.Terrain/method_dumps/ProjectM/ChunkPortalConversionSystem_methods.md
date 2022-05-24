Type: ChunkPortalConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem
	System.Void ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes(ProjectM.StaticTransformIndexConversion transformIndexingConversion)

		transformIndexingConversion.RegisterTransformLookupType<ProjectM.ChunkPortalAuthoring>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem
	System.Void OnUpdate()
		ProjectM.ChunkPortalConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.ChunkPortalConversionSystem/<>c__DisplayClass1_0()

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

		        .ForEach<ProjectM.ChunkPortalAuthoring, ProjectM.PrefabGuidComponent>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem
	static System.Void AddPortal(Unity.Entities.EntityManager dstEntityManager, ProjectM.ChunkPortalAuthoring portalComponent, ProjectM.PrefabGUID prefabGuid, UnityEngine.Transform transform, Unity.Entities.Entity targetEntity, ProjectM.StaticTransformIndex transformIndex)
		System.Int32 local6 = prefabGuid.GuidHash
		ulong local7 = 0
		System.Int32 84 = 84

		System.Boolean boolean = .HasComponent<ProjectM.ChunkScenePortalMetadata>(local7) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.ChunkScenePortalMetadata>(local7) //(Entity entity)
		endif
        

		ProjectM.ChunkScenePortalMetadata componentData = .GetComponentData<ProjectM.ChunkScenePortalMetadata>(local7) //(Entity entity)
		System.Int64 local11 = 2

		if (boolean != False)
            goto INSN_181808300
        endif

		ProjectM.ChunkScenePortalMetadata/Portal item = .Item
		ulong local15 = 0
		  = item.
		System.Int32 transformIndex = item.TransformIndex.TransformIndex

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (transformIndex == 0)
            goto INSN_181808653
        endif

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Quaternion rotation = .rotation

		[instruction error - managed method being called is null]

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		System.Int32 chunkPortalIndex = portalComponent.ChunkPortalIndex
		Unity.Mathematics.float4 float4 = float4x4.c1

		.set_Item()
		float4x4. = local6
		float4x4. = 0
		float4x4. = local6
		float4x4. = 0
		float4x4. = local6
		float4x4. = 0
		float4x4. = local6
		float4x4. = 0
		float4x4.c0 = local6
		float4x4.c1 = 0
		float4x4.c2 = local6
		float4x4.c3 = 0
		float4x4. = local6

		.SetComponentData<ProjectM.ChunkScenePortalMetadata>()
		return

		INSN_181808653:
		chunkPortalIndex = local41

		System.String string = System.String.Format("Multiple portals in subscene with the same portal index {0}! Not supported.", chunkPortalIndex) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string, portalComponent) //(Object message, Object context)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


