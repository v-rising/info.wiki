Type: <>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropItemsBuffer, Unity.Transforms.Translation& translation)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		this.ExecuteDropOnGround()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void ReadFromDisplayClass(ProjectM.DropInventorySystem/<>c__DisplayClass7_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.createDropTableItemsJob = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		this. = 
		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> relicsDroppedBuffer = displayClass.relicsDroppedBuffer
		this.relicsDroppedBuffer = relicsDroppedBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void WriteToDisplayClass(ProjectM.DropInventorySystem/<>c__DisplayClass7_0& displayClass)
		  = this.
		  = this.
		displayClass.createDropTableItemsJob = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		displayClass. = 
		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> relicsDroppedBuffer = this.relicsDroppedBuffer
		displayClass.relicsDroppedBuffer = relicsDroppedBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	System.Void ScheduleTimeInitialize(ProjectM.DropInventorySystem componentSystem, ProjectM.DropInventorySystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DropInventorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy/ProjectM.RunWithoutJobSystem_00000BC3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy <>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy>()
		return


