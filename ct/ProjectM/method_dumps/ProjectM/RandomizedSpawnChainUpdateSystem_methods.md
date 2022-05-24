Type: RandomizedSpawnChainUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTime = constant15

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._SpawnChainDebugEnabled = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	System.Void OnUpdate()
		ulong local4 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()

		    System.Boolean boolean2 = .HasSingleton()
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		    [instruction error - managed method being called is null]
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    dependency. = <>OnUpdate_LambdaJob0_entityQuery
		    dependency. = local4
		    dependency. = <>OnUpdate_LambdaJob0_entityQuery
		    dependency. = local4
		    dependency. = <>OnUpdate_LambdaJob0_entityQuery
		    dependency. = local4
		    dependency. = <>OnUpdate_LambdaJob0_entityQuery
		    dependency. = local4

		    if (_PrefabCollectionSystem == 0)
		        dependency.jobGroup = <>OnUpdate_LambdaJob0_entityQuery
		        dependency. = local4

		        Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		        base.set_Dependency()
		        ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		        Unity.Jobs.JobHandle dependency2 = .Dependency

		        _SpawnBarrier2.AddJobHandleForProducer()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.RandomizedSpawnChainUpdateSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.RandomizedSpawnChain>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformIndex>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


