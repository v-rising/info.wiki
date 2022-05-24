Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer>& followingMods)
		ulong local3 = 0

		T item = .Item
		  = .
		  = .
		  = .

		System.Int32 length = followingMods.Length

		T item2 = .Item
		  = .
		  = .

		if (constant23 == constant25)

		    T item3 = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)
                    goto INSN_1827A285B
                endif
		    endif
            

		    System.Boolean boolean3 = .RemoveModification()
		endif
        

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 != False)
            goto INSN_1827A2C72
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_1827A2C72
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean6 = this.HasComponent()

		if (boolean6 != False)
            goto INSN_1827A2945
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> dynamicBuffer = .AddBuffer<ProjectM.FollowerBuffer>()

		INSN_1827A2945:

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		ulong local28 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1827A29E4
        endif

		T item5 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item5 != 0)
            goto INSN_1827A2A36
        endif
		local28 += 1

		System.Int32 length3 = .Length

		INSN_1827A29E4:

		[instruction error - managed method being called is null]
		  = length3.

		System.Int32 int32 = .Add(entity) //(T elem)

		INSN_1827A2A36:

		[instruction error - managed method being called is null]

		if (int32 != 0)
            goto INSN_1827A2C72
        endif

		if (int32 > 0)
            goto INSN_1827A2C72
        endif
		ulong local36 = 0

		Unity.Mathematics.float2 float2 = .NextFloat2Direction()
		Unity.Mathematics.Random random = this.random
		ulong local40 = 0
		System.UInt32 local41 = random.state
		this.random = local41

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_1827A2C0A
        endif

		T item6 = .Item
		  = .

		System.Boolean boolean7 = .HasComponent()

		if (boolean7 == False)
            goto INSN_1827A2BE0
        endif

		T item7 = .Item
		  = .
		  = .
		  = .

		INSN_1827A2BE0:
		local40 += 1

		System.Int32 length5 = .Length
		local36 += 1

		INSN_1827A2C0A:

		.set_Item()

		INSN_1827A2C72:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> getFollowerBuffer = displayClass.getFollowerBuffer
		System.Double elapsedTime = displayClass.elapsedTime
		  = displayClass.
		this.elapsedTime = elapsedTime
		Unity.Mathematics.Random random = displayClass.random
		this.getFollowerBuffer = getFollowerBuffer
		this.random = random
		this. = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)
		System.Double elapsedTime = this.elapsedTime
		  = this.
		displayClass.elapsedTime = elapsedTime
		Unity.Mathematics.Random random = this.random
		displayClass.getFollowerBuffer = constant1
		displayClass.random = random
		displayClass. = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.FollowerSystem componentSystem, ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FollowerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Follower>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Follower_0 = constant14
		this._ComponentDataFromEntity_Follower_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant18
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant21
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FollowerBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_FollowerBuffer_3 = constant23
		this. = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_000000F7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


