Type: <>c__DisplayClass_SetRendererState


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelRendererComponent renderer, ProjectM.Hybrid.HybridModel& hybridModel)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)
		else

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.Hideable item = .Item
		        System.Boolean local7 = item == 0
		    endif
            

		    renderer.SetRendererEnabledState(local7) //(Boolean state)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelRendererComponent hybridModelRendererComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelRendererComponent, hybridModel) //(HybridModelRendererComponent renderer, HybridModel& hybridModel)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem componentSystem, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetAndSetHybridModelTransformSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.LocalControlled> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.LocalControlled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_LocalControlled_0 = constant13
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hideable> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Hideable>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Hideable_1 = constant15
		this._ComponentDataFromEntity_Hideable_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState <>c__DisplayClass_SetRendererState = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState>()
		return


