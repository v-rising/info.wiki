Type: <>c__DisplayClass_FindExistingBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void OriginalLambdaBody(Unity.Entities.Entity e, ProjectM.Buff& b, ProjectM.PrefabGUID& prefabGUID)

		[instruction error - managed method being called is null]

		if (b != 0)

		    [instruction error - managed method being called is null]

		    if (b != 0)
		        this.alreadyHasBuff = True
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void ReadFromDisplayClass(ProjectM.UseConsumableSystem/<>c__DisplayClass17_0& displayClass)
		this.character = constant1
		ProjectM.ApplyBuffOnConsume applyBuffOnConsume = displayClass.applyBuffOnConsume
		this.applyBuffOnConsume = applyBuffOnConsume
		System.Boolean alreadyHasBuff = displayClass.alreadyHasBuff
		this.alreadyHasBuff = alreadyHasBuff
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void WriteToDisplayClass(ProjectM.UseConsumableSystem/<>c__DisplayClass17_0& displayClass)
		displayClass.character = constant1
		ProjectM.ApplyBuffOnConsume applyBuffOnConsume = this.applyBuffOnConsume
		displayClass.applyBuffOnConsume = applyBuffOnConsume
		System.Boolean alreadyHasBuff = this.alreadyHasBuff
		displayClass.alreadyHasBuff = alreadyHasBuff
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	System.Void ScheduleTimeInitialize(ProjectM.UseConsumableSystem componentSystem, ProjectM.UseConsumableSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UseConsumableSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff/ProjectM.RunWithoutJobSystem_00000E9C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff <>c__DisplayClass_FindExistingBuff = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff>()
		return


