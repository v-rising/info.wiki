Type: SpawnChainTransitionSystem_PreDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreDestroy
	System.Void OnCreateSystem()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreDestroy
	System.Void OnUpdate()
		System.Int32 3 = 3

		this..ctor(3) //(Allocator label)
		System.Int32 3 = 3

		this..ctor(3) //(Allocator label)

		base.UpdateSpawnChainTransitions()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		Unity.Jobs.JobHandle dependency = base.Dependency

		_SpawnBarrier.AddJobHandleForProducer()

		Unity.Jobs.JobHandle dependency2 = _SpawnBarrier.Dependency

		_SpawnBarrier.Complete()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]

		this.Dispose()

		this.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreDestroy
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreDestroy
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


