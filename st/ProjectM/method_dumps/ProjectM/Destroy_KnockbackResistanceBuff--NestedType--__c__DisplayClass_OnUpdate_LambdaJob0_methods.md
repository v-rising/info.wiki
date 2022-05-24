Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ChangeKnockbackResistanceBuffModification& modification, ProjectM.Buff& buff)
		ulong local4 = 0

		if (constant6 != local4)

		    T item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean = .RemoveModification()
		    ulong local11 = 0
		    modification.ModificationId = local11

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Destroy_KnockbackResistanceBuff/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getBuffable = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getKnockbackResistanceModification = displayClass.getKnockbackResistanceModification
		this. = 
		  = displayClass.
		this.getKnockbackResistanceModification = getKnockbackResistanceModification
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Destroy_KnockbackResistanceBuff/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getBuffable = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> getKnockbackResistanceModification = this.getKnockbackResistanceModification
		displayClass. = 
		  = this.
		displayClass.getKnockbackResistanceModification = getKnockbackResistanceModification
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ChangeKnockbackResistanceBuffModification changeKnockbackResistanceBuffModification = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_KnockbackResistanceBuff componentSystem, ProjectM.Destroy_KnockbackResistanceBuff/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_KnockbackResistanceBuff componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000845$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_KnockbackResistanceBuff/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


