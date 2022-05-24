Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Shared.Relic& relic, Unity.Entities.DestroyTag& destroy, ProjectM.DestroyData& destroyData)
		ulong local5 = 0
		ulong local6 = 0

		if ( > local6)

		    System.Boolean boolean = ProjectM.InventoryUtilities.HasItemInInventory()

		    if (boolean != False)

		        .Add()

		        .Add()
		    endif
            
		    local6 += 1
		    local6 += 8
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> buffer = .GetBuffer<ProjectM.RelicDropped>()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RelicDestroySystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> inventories = displayClass.inventories
		this.entityManager = constant1
		Unity.Entities.Entity uniqueDropTable = displayClass.uniqueDropTable
		this.inventories = inventories
		this.uniqueDropTable = uniqueDropTable
		Unity.Collections.NativeList`1<Unity.Entities.Entity> inventoriesContainingDestroyedRelic = displayClass.inventoriesContainingDestroyedRelic
		this.inventoriesContainingDestroyedRelic = inventoriesContainingDestroyedRelic
		Unity.Collections.NativeList`1<Unity.Entities.Entity> relics = displayClass.relics
		this.relics = relics
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RelicDestroySystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> inventories = this.inventories
		displayClass.entityManager = constant1
		Unity.Entities.Entity uniqueDropTable = this.uniqueDropTable
		displayClass.inventories = inventories
		displayClass.uniqueDropTable = uniqueDropTable
		Unity.Collections.NativeList`1<Unity.Entities.Entity> inventoriesContainingDestroyedRelic = this.inventoriesContainingDestroyedRelic
		displayClass.inventoriesContainingDestroyedRelic = inventoriesContainingDestroyedRelic
		Unity.Collections.NativeList`1<Unity.Entities.Entity> relics = this.relics
		displayClass.relics = relics
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData_Tag`1/Runtime<Unity.Entities.DestroyTag> runtime_destroy = runtimes.runtime_destroy
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Shared.Relic relic = .For(local5) //(Int32 i)

		    Unity.Entities.DestroyTag destroyTag = .For(local5) //(Int32 i)

		    ProjectM.DestroyData destroyData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RelicDestroySystem componentSystem, ProjectM.RelicDestroySystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RelicDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000D0E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


