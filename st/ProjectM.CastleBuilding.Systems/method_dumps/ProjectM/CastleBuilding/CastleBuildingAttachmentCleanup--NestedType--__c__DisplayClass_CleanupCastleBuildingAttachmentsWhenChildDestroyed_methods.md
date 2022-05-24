Type: <>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void OriginalLambdaBody(Unity.Entities.Entity childEntity, Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>& parentsBuffer, Unity.Entities.DestroyTag& destroy)
		ulong local5 = 0

		System.Int32 length = parentsBuffer.Length

		if (length > 0)

		    T item = parentsBuffer.Item
		      = .

		    System.Boolean boolean = parentsBuffer.TryGetSyncedEntity()

		    if (boolean != False)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean == False)

		            System.Boolean boolean2 = this.HasComponent()

		            if (boolean2 != False)

		                Unity.Entities.DynamicBuffer`1<T> item2 = this.Item
		                ulong local14 = 0

		                System.Int32 length2 = this.Length

		                if (length2 > 0)

		                    T item3 = this.Item
		                      = .

		                    System.Boolean boolean3 = this.TryGetSyncedEntity()

		                    if (boolean3 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean3 != False)
                                    goto INSN_184966A75
                                endif
		                    endif
                            
		                    local14 += 1

		                    System.Int32 length3 = this.Length
		                endif
                        

		                UnityEngine.Debug.LogError("Did not find child in parents child-buffer when cleaning upp attached children!") //(Object message)
		            endif
                    
		            local5 += 1

		            System.Int32 length4 = parentsBuffer.Length
		        endif
                

		        parentsBuffer.Clear()
		        return

		        INSN_184966A75:

		        parentsBuffer.RemoveAt()

		        Unity.Entities.Entity entity = .CreateEntity()

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getChildrenBuffer = constant1
		this. = 
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getChildrenBuffer = constant1
		displayClass. = 
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed/LambdaParameterValueProviders/Runtimes& runtimes)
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

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup componentSystem, ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleBuildingAttachmentCleanup componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed/ProjectM.CastleBuilding.RunWithoutJobSystem_00000088$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed <>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed>()
		return


