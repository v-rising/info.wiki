Type: ScriptMapperPrepareDependenciesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperPrepareDependenciesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper orCreateSystem = world.GetOrCreateSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = orCreateSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperPrepareDependenciesSystem
	System.Void OnUpdate()

		System.Boolean boolean = base.HasSingleton<ProjectM.GameDataInitializedSingleton>()

		if (boolean != False)
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    _SpawnBarrier.NewCommandBuffer(True, True) //(Boolean restrictForCurrentSyncPoint_Hard, Boolean restrictForCurrentSyncPoint_Frame)

		    Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		    ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		    _DestroyBarrier.NewCommandBuffer(True, True) //(Boolean restrictForCurrentSyncPoint_Hard, Boolean restrictForCurrentSyncPoint_Frame)

		    Unity.Entities.EntityCommandBuffer entityCommandBuffer2 = .CreateCommandBuffer()

		    _ScriptMapper.PrepareDependencies()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperPrepareDependenciesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperPrepareDependenciesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


