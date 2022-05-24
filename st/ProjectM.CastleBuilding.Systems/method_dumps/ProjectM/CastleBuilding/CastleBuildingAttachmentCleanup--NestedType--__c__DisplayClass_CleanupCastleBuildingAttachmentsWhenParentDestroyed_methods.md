Type: <>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void OriginalLambdaBody(Unity.Entities.Entity parentEntity, Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>& childrenBuffer, Unity.Entities.DestroyTag& destroy)

		System.Int32 length = childrenBuffer.Length

		if (length != 0)
		    ulong local6 = 0

		    System.Int32 length2 = childrenBuffer.Length

		    if (length2 > 0)

		        T item = childrenBuffer.Item
		          = .

		        System.Boolean boolean = childrenBuffer.TryGetSyncedEntity()

		        if (boolean != False)

		            System.Boolean boolean2 = this.HasComponent()

		            if (boolean2 != False)

		                Unity.Entities.DynamicBuffer`1<T> item2 = this.Item
		                ulong local13 = 0

		                System.Int32 length3 = this.Length

		                if (length3 > 0)

		                    T item3 = this.Item
		                      = .

		                    System.Boolean boolean3 = this.TryGetSyncedEntity()

		                    if (boolean3 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean3 != False)
                                    goto INSN_18496704B
                                endif
		                    endif
                            
		                    local13 += 1

		                    System.Int32 length4 = this.Length
		                endif
                        

		                UnityEngine.Debug.LogError("Did not find parent in childs parent-buffer when cleaning upp attached parents!") //(Object message)
		            endif
                    
		            local6 += 1

		            System.Int32 length5 = childrenBuffer.Length
		        endif
                

		        childrenBuffer.Clear()
		    endif
            
		    return

		    INSN_18496704B:

		    childrenBuffer.RemoveAt()

		    Unity.Entities.Entity entity = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> getAttachToParentsBuffer = displayClass.getAttachToParentsBuffer
		  = displayClass.
		this.getAttachToParentsBuffer = getAttachToParentsBuffer
		this. = 
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getAttachToParentsBuffer = constant1
		displayClass. = 
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DestroyTag destroyTag = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup componentSystem, ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleBuildingAttachmentCleanup componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed/ProjectM.CastleBuilding.RunWithoutJobSystem_00000091$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed <>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed>()
		return


