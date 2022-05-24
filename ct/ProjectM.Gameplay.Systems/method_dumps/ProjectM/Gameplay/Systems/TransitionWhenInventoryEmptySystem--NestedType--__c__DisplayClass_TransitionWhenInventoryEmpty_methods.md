Type: <>c__DisplayClass_TransitionWhenInventoryEmpty


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TransitionWhenInventoryIsEmpty& transitionWhenEmpty, ProjectM.SpawnChainChild& spawnChainChild, ProjectM.InventoryOwner& inventoryOwner)
		ulong local5 = 0
		System.Int32 96 = 96

		if (transitionWhenEmpty.HasSpawned != False)
		      = this.
		    ulong local7 = 0
		      = local5.

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean != False)
		        System.Int64 local10 = 1

		        if ( > local7)
		            ulong local11 = 0

		            [instruction error - managed method being called is null]
		            Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> local13 = this.getInventory

		            [instruction error - managed method being called is null]

		            if (local5 == 0)
		                local7 += 1
		                local7 += 24
		            else
		            endif
                    
		        endif
                

		        if (local10 == 0)
                    goto INSN_181C55DCD
                endif

		        Unity.Entities.Entity entity = .CreateEntity()
		          = transitionWhenEmpty.

		        .AddComponent<ProjectM.SpawnChainTransitionEvent>()

		        INSN_181C55DCD:
		        transitionWhenEmpty.WasEmpty = local10
		    endif
            
		    return
		endif
        
		transitionWhenEmpty.HasSpawned = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getInventory = constant1
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getInventory = constant1
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpawnChainChild> runtime_spawnChainChild = runtimes.runtime_spawnChainChild
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TransitionWhenInventoryIsEmpty transitionWhenInventoryIsEmpty = .For(local5) //(Int32 i)

		    ProjectM.SpawnChainChild spawnChainChild = .For(local5) //(Int32 i)

		    ProjectM.InventoryOwner inventoryOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem componentSystem, ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TransitionWhenInventoryEmptySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000016C0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty <>c__DisplayClass_TransitionWhenInventoryEmpty = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.TransitionWhenInventoryEmptySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransitionWhenInventoryEmpty>()
		return


