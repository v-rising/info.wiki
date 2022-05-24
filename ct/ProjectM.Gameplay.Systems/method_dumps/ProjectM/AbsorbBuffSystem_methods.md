Type: AbsorbBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.StatChangeEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._HealthChangeQuery = constant17
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbsorbBuff>()
		local4[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType3

		[instruction error - managed method being called is null]
		this._AbsorbBuffQuery = constant25

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		Unity.Entities.EntityQuery _HealthChangeQuery = this._HealthChangeQuery

		base.RequireForUpdate(_HealthChangeQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _AbsorbBuffQuery = this._AbsorbBuffQuery

		base.RequireForUpdate(_AbsorbBuffQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArrayAsync()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray2 = .CreateArchetypeChunkArrayAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbsorbBuff> componentTypeHandle = .GetComponentTypeHandle<ProjectM.AbsorbBuff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Buff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.StatChangeEvent>()
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem.ScrollingCombatTextEventPrefab

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		ulong local28 = 0

		Unity.Entities.Entity sCTCollection = _PrefabCollectionSystem2.SCTCollection

		ProjectM.SCTTypeCollection componentData = _PrefabCollectionSystem2.GetComponentData<ProjectM.SCTTypeCollection>(local28) //(Entity entity)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()

		Unity.Jobs.JobHandle dependency2 = .Dependency
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.AbsorbBuffSystem/ApplyAbsorbsJob>()

		base.set_Dependency()
		ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		Unity.Jobs.JobHandle dependency3 = .Dependency

		_SpawnBarrier2.AddJobHandleForProducer()
		ProjectM.DestroyBarrier _DestroyBarrier2 = this._DestroyBarrier

		Unity.Jobs.JobHandle dependency4 = .Dependency

		_DestroyBarrier2.AddJobHandleForProducer()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


