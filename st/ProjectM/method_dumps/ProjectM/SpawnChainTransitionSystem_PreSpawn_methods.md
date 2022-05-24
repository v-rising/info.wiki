Type: SpawnChainTransitionSystem_PreSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreSpawn
	System.Void OnCreateSystem()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreSpawn
	System.Void OnUpdate()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		[instruction error - managed method being called is null]

		base.UpdateSpawnChainTransitions()
		ProjectM.SpawnBarrier _SpawnBarrier3 = this._SpawnBarrier

		Unity.Jobs.JobHandle dependency = .Dependency

		_SpawnBarrier3.AddJobHandleForProducer()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreSpawn
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem_PreSpawn
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


