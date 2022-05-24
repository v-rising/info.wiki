Type: NetherSpawnPositionConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem
	System.Void ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes(ProjectM.StaticTransformIndexConversion transformIndexingConversion)

		transformIndexingConversion.RegisterTransformLookupType<ProjectM.NetherSpawnPositionAuthoring>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem
	System.Void OnUpdate()
		ProjectM.NetherSpawnPositionConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.NetherSpawnPositionConversionSystem/<>c__DisplayClass1_0()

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

		        .ForEach<ProjectM.NetherSpawnPositionAuthoring, ProjectM.PrefabGuidComponent>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem
	static System.Void AddSpawnPosition(Unity.Entities.EntityManager dstEntityManager, ProjectM.PrefabGUID prefabGuid, UnityEngine.Transform transform, Unity.Entities.Entity targetEntity, ProjectM.StaticTransformIndex transformIndex)
		System.Int32 local5 = prefabGuid.GuidHash
		System.Int32 84 = 84

		System.Boolean boolean = .HasComponent<ProjectM.NetherSpawnPositionMetadata>(targetEntity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.NetherSpawnPositionMetadata>(targetEntity) //(Entity entity)
		endif
        

		ProjectM.NetherSpawnPositionMetadata componentData = .GetComponentData<ProjectM.NetherSpawnPositionMetadata>(targetEntity) //(Entity entity)
		System.Int64 local10 = 2

		if (boolean != False)
            goto INSN_18110D7F0
        endif
		ulong local11 = 0

		ProjectM.NetherSpawnPositionMetadata/SpawnPosition item = .Item
		ulong local14 = 0
		  = item.

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local14, local10) //(Int32 culture, Boolean bUseUserOverride)

		[instruction error - managed method being called is null]

		if (cultureData != 0)
            goto INSN_18110D8D6
        endif
		local11 += 1

		INSN_18110D8D6:

		..ctor(local11) //(T value)

		if ( == 0)
            goto INSN_18110DB65
        endif

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Quaternion rotation = .rotation

		[instruction error - managed method being called is null]

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x4.c2
		Unity.Mathematics.float4 float42 = float4x4.c3

		System.Int32 value = .Value

		.set_Item()
		value. = float4
		value. = float42
		value. = float4
		value. = float42
		value. = float4
		value. = float42
		value. = float4
		value. = float42
		value.m_value = float4
		value. = float42
		value. = float4
		value. = float42
		value. = float4

		.SetComponentData<ProjectM.NetherSpawnPositionMetadata>()
		return

		INSN_18110DB65:

		System.String string = System.String.Format("Chunk has more than maximum amount of NetherSpawnPositions. Max right now is {0} per Chunk! Not supported.", value) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


