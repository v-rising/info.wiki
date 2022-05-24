Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.ServerControlsPositionModifications& modifications)

		if (constant6 != 0)

		    ProjectM.IsSpellControlled item = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean = .RemoveModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Destroy_ServerControlsPositionSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getIsSpellControlled = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getIsSpellControlledModifications = displayClass.getIsSpellControlledModifications
		this. = 
		  = displayClass.
		this.getIsSpellControlledModifications = getIsSpellControlledModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Destroy_ServerControlsPositionSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getIsSpellControlled = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getIsSpellControlledModifications = this.getIsSpellControlledModifications
		displayClass. = 
		  = this.
		displayClass.getIsSpellControlledModifications = getIsSpellControlledModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ServerControlsPositionModifications serverControlsPositionModifications = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_ServerControlsPositionSystem componentSystem, ProjectM.Destroy_ServerControlsPositionSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_ServerControlsPositionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000007F2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_ServerControlsPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


