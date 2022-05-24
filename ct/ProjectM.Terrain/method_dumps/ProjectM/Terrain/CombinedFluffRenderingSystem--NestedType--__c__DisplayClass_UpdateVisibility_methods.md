Type: <>c__DisplayClass_UpdateVisibility


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BatchedFluffVisibilities> fluffVisibilities, ProjectM.Terrain.BatchedFluffBatchData& batchData, ProjectM.Terrain.BatchedRenderingData& renderingData)

		if (batchData.VisibilityDirtied != False)
		    batchData.VisibilityDirtied = False

		    System.Int32 length = fluffVisibilities.Length
		    System.Int64 local5 = 64
		    ulong local6 = 0

		    if (local5 > 0)

		        ProjectM.Terrain.BatchedFluffVisibilities item = fluffVisibilities.Item
		        System.Boolean local9 = item != 0
		        local6 += 1
		        batchData. = local9

		        if (item == 0)
		        endif
                

		        if (local5 >= local5)
                    goto INSN_182B21C3C
                endif
		        local5 -= local5

		        INSN_182B21C3C:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void ReadFromDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)
		Unity.Collections.NativeArray`1<System.Int32> fluffVisibilityData = displayClass.fluffVisibilityData
		System.Boolean visibilityChanged = displayClass.visibilityChanged
		this.visibilityChanged = visibilityChanged
		this.fluffVisibilityData = fluffVisibilityData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void WriteToDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)
		Unity.Collections.NativeArray`1<System.Int32> fluffVisibilityData = this.fluffVisibilityData
		displayClass.visibilityChanged = constant1
		displayClass.fluffVisibilityData = fluffVisibilityData
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Terrain.BatchedFluffBatchData batchedFluffBatchData = .For(local5) //(Int32 i)

		    ProjectM.Terrain.BatchedRenderingData batchedRenderingData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.CombinedFluffRenderingSystem componentSystem, ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CombinedFluffRenderingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass34_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility/ProjectM.Terrain.RunWithoutJobSystem_00000346$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility <>c__DisplayClass_UpdateVisibility = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility>()
		return


