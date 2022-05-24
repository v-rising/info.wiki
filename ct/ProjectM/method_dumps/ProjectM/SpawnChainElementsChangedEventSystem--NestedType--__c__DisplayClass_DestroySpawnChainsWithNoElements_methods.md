Type: <>c__DisplayClass_DestroySpawnChainsWithNoElements


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void OriginalLambdaBody(ProjectM.SpawnChainData/ActiveElementsChangedEvent& eventData)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item

		    if ( == 0xFFFFFFFFFFFFFFFF)
		        Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void ReadFromDisplayClass(ProjectM.SpawnChainElementsChangedEventSystem/<>c__DisplayClass1_0& displayClass)
		  = displayClass.
		this.getActiveChainElement = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void WriteToDisplayClass(ProjectM.SpawnChainElementsChangedEventSystem/<>c__DisplayClass1_0& displayClass)
		  = this.
		displayClass.getActiveChainElement = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpawnChainData/ActiveElementsChangedEvent activeElementsChangedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	System.Void ScheduleTimeInitialize(ProjectM.SpawnChainElementsChangedEventSystem componentSystem, ProjectM.SpawnChainElementsChangedEventSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnChainElementsChangedEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements/ProjectM.RunWithoutJobSystem_00001867$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements <>c__DisplayClass_DestroySpawnChainsWithNoElements = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnChainElementsChangedEventSystem/ProjectM.<>c__DisplayClass_DestroySpawnChainsWithNoElements>()
		return


