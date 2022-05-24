Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Mountable& mountable, Unity.Transforms.Translation& translation, ProjectM.FeedableInventory& feedableInventory, ProjectM.InventoryOwner& inventoryOwner)
		ulong local6 = 0
		  = translation.

		this.GetUsersInRadius()

		if (mountable.HasNearbyUsers != local6)

		    System.Int32 length = .Length

		    if (length == 0)
		          = feedableInventory.
		        ulong local8 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (length != 0)

		            System.Boolean boolean = .HasComponent()

		            if (boolean != False)

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                .Clear()
		            endif
                    
		            ulong local12 = 0
		              = translation.

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (length == 0)
                        goto INSN_180692A0F
                    endif

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 == False)
                        goto INSN_180692A0F
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		            .Clear()

		            INSN_180692A0F:
		            mountable.HasNearbyUsers = local6
		        endif
                

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_180692BCA
                endif
		          = feedableInventory.
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (length2 == 0)
                    goto INSN_180692AF2
                endif

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_180692AF2
                endif

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        .Clear()

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_180692AF2
                endif

		        System.Int32 item4 = .Item
		          = this.

		        System.Int32 int32 = item4.Add(local6) //(T elem)
		        local6 += 1

		        System.Int32 length4 = .Length

		        INSN_180692AF2:
		        ulong local25 = 0
		          = length4.

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (length4 == 0)
                    goto INSN_180692BC4
                endif

		        System.Boolean boolean4 = .HasComponent(local6) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_180692BC4
                endif

		        Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		        .Clear()

		        System.Int32 length5 = .Length

		        if (length5 <= 0)
                    goto INSN_180692BC4
                endif

		        System.Int32 item6 = .Item
		          = this.

		        System.Int32 int322 = item6.Add(local6) //(T elem)
		        local6 += 1

		        System.Int32 length6 = .Length

		        INSN_180692BC4:
		        mountable.HasNearbyUsers = True

		        INSN_180692BCA:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountInventorySystem_Server/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.userActivityGrid = constant1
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
		this. = 
		  = displayClass.
		this. = constant1
		Unity.Collections.NativeList`1<System.Int32> cachedUsers = displayClass.cachedUsers
		this.cachedUsers = cachedUsers
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.OnlySyncToUserBuffer> getOnlySyncToUserBuffer = displayClass.getOnlySyncToUserBuffer
		this.getOnlySyncToUserBuffer = getOnlySyncToUserBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountInventorySystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.userActivityGrid = constant1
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
		displayClass. = 
		  = this.
		displayClass. = constant1
		Unity.Collections.NativeList`1<System.Int32> cachedUsers = this.cachedUsers
		displayClass.cachedUsers = cachedUsers
		Unity.Entities.BufferFromEntity`1<ProjectM.Network.OnlySyncToUserBuffer> getOnlySyncToUserBuffer = this.getOnlySyncToUserBuffer
		displayClass.getOnlySyncToUserBuffer = getOnlySyncToUserBuffer
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FeedableInventory> runtime_feedableInventory = runtimes.runtime_feedableInventory
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Mountable mountable = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.FeedableInventory feedableInventory = .For(local5) //(Int32 i)

		    ProjectM.InventoryOwner inventoryOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountInventorySystem_Server componentSystem, ProjectM.MountInventorySystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountInventorySystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000BBB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


