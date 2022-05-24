Type: UnitSpawnerUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		ulong local7 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	System.Void OnUpdate()
		System.Int32 120 = 120
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = _GameDataSystem.<RecipeHashLookupMap>k__BackingField
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = _GameDataSystem.<StationBonusLookupMap>k__BackingField

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 120 = 120

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant12 == 0)

		    [instruction error - managed method being called is null]
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	System.Void SpawnUnit(Unity.Entities.Entity stationEntity, ProjectM.PrefabGUID prefabGuid, Unity.Mathematics.float3 spawnBasePosition, System.Int32 count, System.Single minRange, System.Single maxRange, System.Single lifeTime)
		ulong local8 = 0

		[instruction error - managed method being called is null]

		if (local8 == 0)

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		    System.Boolean boolean = world.ContainsKey()

		    if (boolean != False)

		        Unity.Entities.Entity item = world.Item

		        Unity.Entities.World world2 = base.World

		        ProjectM.SpawnBarrier existingSystem = world2.GetExistingSystem<ProjectM.SpawnBarrier>()

		        [instruction error - managed method being called is null]

		        if (existingSystem > 0)
		            ulong local21 = 0

		            Unity.Entities.Entity entity = .Instantiate(item) //(Entity e)
		            ulong local24 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (entity == 0)

		                [instruction error - managed method being called is null]
		                  = entity.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                Unity.Mathematics.float2 float2 = .NextFloat2Direction()
		                Unity.Mathematics.Random _Random = this._Random
		                System.UInt32 local31 = _Random.state
		                this._Random = local31
		                  = local31.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                ProjectM.DebugHelper.LogIfNaN()

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                System.Boolean boolean2 = .HasComponent<ProjectM.LastTranslation>(item) //(Entity entity)

		                if (boolean2 != False)

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]
		                endif
                        

		                if ( <= local21)
                            goto INSN_181DC5E1E
                        endif

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                .AddComponent<ProjectM.Age>(entity) //(Entity e)

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		            endif
                    

		            if ( == local21)
		            endif
                    
		            return
		        endif
                

		        UnityEngine.Debug.LogWarning("PrefabGUID not in PrefabLookupMap!") //(Object message)
		    endif
            

		    UnityEngine.Debug.LogWarning("Trying to Spawn Empry PrefabGUID!") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UnitSpawnerUpdateSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitSpawnerstation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleWorkstation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


