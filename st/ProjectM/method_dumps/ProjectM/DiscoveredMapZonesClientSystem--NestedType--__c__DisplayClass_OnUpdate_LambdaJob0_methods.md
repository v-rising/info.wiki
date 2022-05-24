Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.MapZoneDiscoveredEvent& discEvent)
		  = discEvent.

		System.Int32 int32 = this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DiscoveredMapZonesClientSystem/<>c__DisplayClass3_0& displayClass)
		this.discoveredMapZoneElements = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DiscoveredMapZonesClientSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.discoveredMapZoneElements = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.MapZoneDiscoveredEvent mapZoneDiscoveredEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DiscoveredMapZonesClientSystem componentSystem, ProjectM.DiscoveredMapZonesClientSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DiscoveredMapZonesClientSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000012F2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DiscoveredMapZonesClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


