Type: <>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.Controller& controller)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)

		    T item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item2 = .Item
		          = .
		          = .

		        .set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelUser> getHybridModelUser = displayClass.getHybridModelUser
		Unity.Entities.LookupCache m_Cache = displayClass.getHybridModelUser.m_Cache
		this.getHybridModelUser = getHybridModelUser
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelLocomotionData> getLocomotionData = displayClass.getLocomotionData
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getLocomotionData.m_Cache
		this.getLocomotionData = getLocomotionData
		this.getLocomotionData.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getHybridModelUser = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelLocomotionData> getLocomotionData = this.getLocomotionData
		displayClass.getHybridModelUser.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getLocomotionData.m_Cache
		displayClass.getLocomotionData = getLocomotionData
		displayClass.getLocomotionData.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Controller controller = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetHybridModelLocomotionSystem componentSystem, ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetHybridModelLocomotionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2/ProjectM.Hybrid.RunWithoutJobSystem_000000AD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2 <>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2>()
		return


