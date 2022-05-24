Type: <>c__DisplayClass_SpawnChain_ListenForDestroyedChildren


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnChainChild& spawnChainChild)
		ulong local3 = 0
		  = this.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PlacementDestroyData item = .Item

		    if (item == 1)
		          = this.
		          = this.
		    else
		    endif
            

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181C2184F
            endif

		    ProjectM.DestroyData item2 = .Item

		    if (item2 != 5)
                goto INSN_181C2184F
            endif
		    ProjectM.SpawnChainData/TransitionId onDestroyDueToNoPlayersNearbyTransitionId = this.onDestroyDueToNoPlayersNearbyTransitionId
		      = this.
		      = this.

		    INSN_181C2184F:

		    Unity.Entities.Entity entity = .CreateEntity()
		    System.Int32 spawnChainElementIndex = spawnChainChild.SpawnChainElementIndex

		    .AddComponent<ProjectM.SpawnChainTransitionEvent>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void ReadFromDisplayClass(ProjectM.SpawnChainDestroyedChildTransitionsSystem/<>c__DisplayClass1_0& displayClass)
		  = displayClass.
		this.destroyTransitionId = constant1
		ProjectM.SpawnChainData/TransitionId replaceTransitionId = displayClass.replaceTransitionId
		this. = 
		  = displayClass.
		this.replaceTransitionId = replaceTransitionId
		ProjectM.SpawnChainData/TransitionId onDestroyDueToNoPlayersNearbyTransitionId = displayClass.onDestroyDueToNoPlayersNearbyTransitionId
		this. = 
		  = displayClass.
		this.onDestroyDueToNoPlayersNearbyTransitionId = onDestroyDueToNoPlayersNearbyTransitionId
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void WriteToDisplayClass(ProjectM.SpawnChainDestroyedChildTransitionsSystem/<>c__DisplayClass1_0& displayClass)
		  = this.
		displayClass.destroyTransitionId = constant1
		ProjectM.SpawnChainData/TransitionId replaceTransitionId = this.replaceTransitionId
		displayClass. = 
		  = this.
		displayClass.replaceTransitionId = replaceTransitionId
		ProjectM.SpawnChainData/TransitionId onDestroyDueToNoPlayersNearbyTransitionId = this.onDestroyDueToNoPlayersNearbyTransitionId
		displayClass. = 
		  = this.
		displayClass.onDestroyDueToNoPlayersNearbyTransitionId = onDestroyDueToNoPlayersNearbyTransitionId
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnChainChild spawnChainChild = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	System.Void ScheduleTimeInitialize(ProjectM.SpawnChainDestroyedChildTransitionsSystem componentSystem, ProjectM.SpawnChainDestroyedChildTransitionsSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnChainDestroyedChildTransitionsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlacementDestroyData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlacementDestroyData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlacementDestroyData_0 = constant13
		this._ComponentDataFromEntity_PlacementDestroyData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.DestroyData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_DestroyData_1 = constant15
		this._ComponentDataFromEntity_DestroyData_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren/ProjectM.RunWithoutJobSystem_00001889$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren <>c__DisplayClass_SpawnChain_ListenForDestroyedChildren = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren>()
		return


