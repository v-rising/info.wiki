Type: <>c__DisplayClass_CreateDestroyedEntities


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshot& snapshot, ProjectM.Network.NetworkId& networkId, ProjectM.PrefabGUID& prefabGUID)
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    .Clear()

		    ProjectM.Network.UserBitMask128 none = ProjectM.Network.UserBitMask128.None

		    if ( > local6)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        T item2 = .Item

		        if (constant19 != 0)
		            System.Byte generation = networkId.Generation

		            if (item2 == generation)

		                generation.SetUserBit()

		                .Add()
		            endif
                    
		            local6 += 1
		            local6 += 1
		        endif
                

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)
                    goto INSN_181A8436F
                endif

		        Unity.Entities.Entity entity = .Instantiate(local6) //(Entity e)

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_181A8430B
                endif

		        Unity.Entities.Entity item3 = .Item

		        .AppendToBuffer<ProjectM.Network.UserDestroyedEntityBuffer>()
		        local6 += 1

		        System.Int32 length2 = .Length

		        INSN_181A8430B:

		        .SetComponent<ProjectM.Network.DestroyedEntity>()

		        .SetComponent<ProjectM.Network.NetworkSnapshot>()

		        INSN_181A8436F:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void ReadFromDisplayClass(ProjectM.Network.StoreDestroyedEntitiesSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkSnapshotType,Unity.Entities.Entity> destroyedEntityPrefabs = displayClass.destroyedEntityPrefabs
		this.destroyedEntityPrefabs = destroyedEntityPrefabs
		Unity.Collections.NativeList`1<Unity.Entities.Entity> tempUserList = displayClass.tempUserList
		this.tempUserList = tempUserList
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = displayClass.userEntities
		this.userEntities = userEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.ConnectedUser> connectedUsers = displayClass.connectedUsers
		this.connectedUsers = connectedUsers
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void WriteToDisplayClass(ProjectM.Network.StoreDestroyedEntitiesSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.destroyedEntityPrefabs = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> tempUserList = this.tempUserList
		displayClass.tempUserList = tempUserList
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = this.userEntities
		displayClass.userEntities = userEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.ConnectedUser> connectedUsers = this.connectedUsers
		displayClass.connectedUsers = connectedUsers
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Network.NetworkId> runtime_networkId = runtimes.runtime_networkId
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkSnapshot networkSnapshot = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	System.Void ScheduleTimeInitialize(ProjectM.Network.StoreDestroyedEntitiesSystem componentSystem, ProjectM.Network.StoreDestroyedEntitiesSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StoreDestroyedEntitiesSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.UserEntityNetworkState> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.UserEntityNetworkState>()
		  = bufferFromEntity.
		this._BufferFromEntity_UserEntityNetworkState_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities/ProjectM.Network.RunWithoutJobSystem_000005B4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities <>c__DisplayClass_CreateDestroyedEntities = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities>()
		return


