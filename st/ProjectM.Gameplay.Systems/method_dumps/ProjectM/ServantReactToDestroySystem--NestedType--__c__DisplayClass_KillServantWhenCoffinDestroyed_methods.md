Type: <>c__DisplayClass_KillServantWhenCoffinDestroyed


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void OriginalLambdaBody(ProjectM.ServantCoffinstation& station)
		Unity.Entities.Entity _Entity = station.ConnectedServant._Entity

		System.Boolean boolean = .HasComponent(_Entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    if (item == 0)
		        ulong local6 = 0

		        Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		    else
		        ulong local11 = 0

		        ProjectM.Shared.DestroyUtility.DestroyWithReason()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void ReadFromDisplayClass(ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void WriteToDisplayClass(ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ServantCoffinstation servantCoffinstation = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	System.Void ScheduleTimeInitialize(ProjectM.ServantReactToDestroySystem componentSystem, ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantReactToDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantData_0 = constant10
		this._ComponentDataFromEntity_ServantData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed/ProjectM.RunWithoutJobSystem_00000D9A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed <>c__DisplayClass_KillServantWhenCoffinDestroyed = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed>()
		return


