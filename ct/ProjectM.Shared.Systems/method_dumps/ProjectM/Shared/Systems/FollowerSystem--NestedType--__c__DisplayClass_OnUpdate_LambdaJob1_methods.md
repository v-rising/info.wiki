Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer>& followerBuffer)

		System.Int32 length = followerBuffer.Length

		T item = .Item
		  = .

		System.Boolean boolean = this.HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)
                    goto INSN_1827A5FC1
                endif
		    endif
            

		    followerBuffer.RemoveAt(length) //(Int32 index)
		else

		    T item2 = .Item
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 != False)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean5 == False)
                        goto INSN_1827A5FC1
                    endif
		        endif
                

		        followerBuffer.RemoveAt(length) //(Int32 index)

		        this.set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)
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

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.FollowerSystem componentSystem, ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FollowerSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Follower>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Follower_0 = constant13
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant17
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant19
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Shared.Systems.RunWithoutJobSystem_00000100$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


