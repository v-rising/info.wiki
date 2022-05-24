Type: <>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.InventoryOwner& inventoryOwner, ProjectM.DestroyData& destroyData)
		  = this.
		ulong local6 = 0
		System.Int32 version = inventoryOwner.ExternalInventoryEntity._Entity.Version

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)

		    if ( > local6)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (constant4 != 0)
		            Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		            ProjectM.Shared.DestroyUtility.DestroyWithReason()
		        endif
                
		        local6 += 1
		        local6 += 24
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void ReadFromDisplayClass(ProjectM.DropInventorySystem/<>c__DisplayClass7_1& displayClass)
		  = displayClass.
		this.getInventory = constant1
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void WriteToDisplayClass(ProjectM.DropInventorySystem/<>c__DisplayClass7_1& displayClass)
		  = this.
		displayClass.getInventory = constant1
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.InventoryOwner inventoryOwner = .For(local5) //(Int32 i)

		    ProjectM.DestroyData destroyData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	System.Void ScheduleTimeInitialize(ProjectM.DropInventorySystem componentSystem, ProjectM.DropInventorySystem/<>c__DisplayClass7_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DropInventorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy/ProjectM.RunWithoutJobSystem_00000BCC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy <>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy>()
		return


