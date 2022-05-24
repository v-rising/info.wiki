Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.PathSettings& pathSettings)
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		..ctor(2) //(Allocator allocator)

		.Add()

		System.Int32 length = .Length

		if (length > 0)
		    ulong local4 = 0
		    ulong local5 = 0

		    Unity.Entities.Entity item = .Item
		    ulong local7 = 0

		    .RemoveAtSwapBack(local7) //(Int32 index)

		    .Add(local7) //(T& value)

		    Unity.Entities.Entity item2 = .Item
		      = item2.

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		    ulong local10 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        ProjectM.PathWaypointNeighbours item4 = .Item

		        System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (boolean == False)

		            System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		            if (boolean2 == False)

		                T item5 = .Item
		                  = .

		                [instruction error - managed method being called is null]
		                  = .

		                [instruction error - managed method being called is null]
		                UnityEngine.Color pathColor = pathSettings.PathColor
		                  = .
		                ulong local22 = 0

		                DebugExtension.DrawThickLine()

		                .Add()
		            endif
                    
		            local10 += 1

		            System.Int32 length3 = .Length
		        endif
                

		        if (constant55 == 1)
                    goto INSN_18078C5AA
                endif

		        [instruction error - managed method being called is null]

		        if (length2 == 0)
                    goto INSN_18078C5AA
                endif

		        T item6 = .Item
		          = .

		        [instruction error - managed method being called is null]
		          = .

		        [instruction error - managed method being called is null]
		        UnityEngine.Color pathColor2 = pathSettings.PathColor
		          = .

		        DebugExtension.DrawThickLine()

		        INSN_18078C5AA:

		        System.Int32 length4 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.PathSettings pathSettings = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PathDebugSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(PathDebugSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PathWaypointNode> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PathWaypointNode>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PathWaypointNode_0 = constant12
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> bufferFromEntity = .GetBufferFromEntity<ProjectM.PathWaypointNeighbours>()
		  = bufferFromEntity.
		this._BufferFromEntity_PathWaypointNeighbours_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000099D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PathDebugSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


