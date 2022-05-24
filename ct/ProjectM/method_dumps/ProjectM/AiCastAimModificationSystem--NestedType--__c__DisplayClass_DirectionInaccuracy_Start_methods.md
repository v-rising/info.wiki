Type: <>c__DisplayClass_DirectionInaccuracy_Start


	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    T item = .Item
		      = .
		    this.random = constant12

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void ReadFromDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void WriteToDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	System.Void ScheduleTimeInitialize(ProjectM.AiCastAimModificationSystem componentSystem, ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiCastAimModificationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityDirectionInaccuracy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityDirectionInaccuracy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityDirectionInaccuracy_0 = constant9
		this._ComponentDataFromEntity_AbilityDirectionInaccuracy_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start/ProjectM.RunWithoutJobSystem_0000147B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start <>c__DisplayClass_DirectionInaccuracy_Start = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start>()
		return


