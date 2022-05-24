Type: <>c__DisplayClass_HealOverTime


	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Age& age, ProjectM.HealingBuff& healingBuff, ProjectM.Buff& buff)

		if (entity < )
		    ulong local5 = 0

		    [instruction error - managed method being called is null]

		    if (healingBuff.AffectRecovery != False)
		    endif
            
		    EntityCommandBufferSafe commandBuffer = this.commandBuffer
		    ulong local7 = 0

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void ReadFromDisplayClass(ProjectM.HealingBuffSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.deltaTime = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void WriteToDisplayClass(ProjectM.HealingBuffSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.deltaTime = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.HealingBuff> runtime_healingBuff = runtimes.runtime_healingBuff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.HealingBuff healingBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	System.Void ScheduleTimeInitialize(ProjectM.HealingBuffSystem componentSystem, ProjectM.HealingBuffSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HealingBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime/ProjectM.RunWithoutJobSystem_000003E7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime <>c__DisplayClass_HealOverTime = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HealingBuffSystem/ProjectM.<>c__DisplayClass_HealOverTime>()
		return


