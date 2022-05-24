Type: CastleBuffsTickSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsTickSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant17

		Unity.Entities.World world2 = base.World

		ProjectM.PostUpdateBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._HealthChangeBarrier = existingSystem2
		this.TimeElapsed = 0
		this.shouldUpdate = False
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleDecayAndRegen>()
		local13[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local13[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Health>()
		local13[2] = componentType3
		entityQueryDesc.All = local13

		if (componentType3 != 0)
		    local10[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._Query = constant44
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsTickSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsTickSystem
	System.Void OnUpdate()
		ProjectM.PostUpdateBarrier _HealthChangeBarrier = this._HealthChangeBarrier

		[instruction error - managed method being called is null]

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime
		this.TimeElapsed = deltaTime

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		    System.Int64 local11 = 0x5E8
		    this.TickTime = deltaTime
		    System.Int64 local13 = 0x38000000
		    local13 += local11
		endif
        

		if (this.shouldUpdate == False)
            goto INSN_184BDD57B
        endif

		System.Int32 int32 = .CalculateEntityCount()
		this.shouldUpdate = False

		System.Int32 int322 = .CalculateEntityCount()
		System.Boolean shouldStartOver = this.shouldStartOver
		System.Int64 local19 = 15

		System.Boolean boolean2 = .UpdateChunkRange(int322, local19, 1, shouldStartOver) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency, Boolean resetRange)

		if (boolean2 == False)
            goto INSN_184BDD375
        endif
		this.shouldUpdate = False

		INSN_184BDD375:

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleHeartConnection> componentTypeHandle = .GetComponentTypeHandle<ProjectM.CastleBuilding.CastleHeartConnection>()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleDecayAndRegen> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleDecayAndRegen>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Health>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EditableTileModel>()
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.ApplyDecayOrRegenJob>()

		base.set_Dependency()
		ProjectM.PostUpdateBarrier _HealthChangeBarrier2 = this._HealthChangeBarrier

		Unity.Jobs.JobHandle dependency2 = .Dependency

		_HealthChangeBarrier2.AddJobHandleForProducer()
		this.shouldStartOver = False

		INSN_184BDD57B:
		System.Single timeElapsed = this.TimeElapsed
		System.Single tickTime = this.TickTime

		if (timeElapsed <= tickTime)
            goto INSN_184BDD7C3
        endif

		if (this.shouldUpdate == False)
            goto INSN_184BDD7B4
        endif

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleHeartConnection> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.CastleBuilding.CastleHeartConnection>()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleDecayAndRegen> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.CastleDecayAndRegen>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Health>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.EditableTileModel>()
		Unity.Entities.EntityQuery _Query2 = this._Query

		Unity.Jobs.JobHandle dependency3 = .Dependency
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.ApplyDecayOrRegenJob>()

		base.set_Dependency()
		ProjectM.PostUpdateBarrier _HealthChangeBarrier3 = this._HealthChangeBarrier

		Unity.Jobs.JobHandle dependency4 = .Dependency

		_HealthChangeBarrier3.AddJobHandleForProducer()
		System.Single timeElapsed2 = this.TimeElapsed

		INSN_184BDD7B4:
		this.shouldUpdate = True
		this.TimeElapsed = timeElapsed2

		INSN_184BDD7C3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsTickSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsTickSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


