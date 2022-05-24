Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)
		ulong local2 = 0

		if (statChangeEvent.StatType == local2)
		    System.Single change = statChangeEvent.Change
		    ulong local4 = 0

		    if (change < local4)
		        Unity.Entities.Entity entity = statChangeEvent.Entity

		        System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		        if (boolean != False)
		            Unity.Entities.Entity entity2 = statChangeEvent.Entity

		            ProjectM.EntityCategory item = this.Item

		            if (item <= 1)
                        goto INSN_18081B75D
                    endif
		        endif
                
		        Unity.Entities.Entity source = statChangeEvent.Source

		        System.Boolean boolean2 = .HasComponent(source) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_18081B75D
                endif
		        Unity.Entities.Entity source2 = statChangeEvent.Source

		        ProjectM.EntityOwner item2 = .Item

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_18081B75D
                endif
		          = boolean3.
		        this.getUnitStats = constant27
		          = boolean3.
		        this.getUnitStats = change
		          = boolean3.
		        this.getUnitStats = constant27
		          = boolean3.
		        this.getUnitStats = change
		          = boolean3.
		        this.getUnitStats = constant27
		          = boolean3.
		        this.getUnitStats = change
		          = boolean3.
		        this.getUnitStats = constant27
		        this.getUnitStats = change

		        if (boolean3 != False)
                    goto INSN_18081B530
                endif
		          = boolean3.
		        Unity.Entities.Entity source3 = statChangeEvent.Source
		        this.getUnitStats = constant28
		          = boolean3.
		        this.getUnitStats = change
		          = boolean3.
		        this.getUnitStats = constant28
		          = boolean3.
		        this.getUnitStats = change
		          = boolean3.
		          = boolean3.
		        this.getUnitStats = constant28
		        this.getUnitStats = change
		        this.getUnitStats = boolean3

		        System.Boolean boolean4 = .HasComponent(source3) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_18081B75D
                endif

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        T item4 = .Item
		          = .

		        if (constant39 == 0)
                    goto INSN_18081B6CA
                endif
		          = .

		        if (constant42 != 1)
                    goto INSN_18081B75D
                endif
		        Unity.Mathematics.Random random = this.random
		        System.UInt32 local25 = random.state
		        this.random = local25

		        [instruction error - managed method being called is null]

		        INSN_18081B6CA:
		        Unity.Mathematics.Random random2 = this.random
		        System.UInt32 local28 = random2.state
		        local25 = local28
		        local25 = local28
		        this.random = local25

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        statChangeEvent.Change = constant41

		        INSN_18081B75D:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CriticalStrikeSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Mathematics.Random random = displayClass.random
		  = displayClass.
		this.random = random
		this.getEntityCategory = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getOwner = displayClass.getOwner
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getOwner.m_Cache
		this.getOwner = getOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> getUnitStats = displayClass.getUnitStats
		this.getOwner.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getUnitStats.m_Cache
		this.getUnitStats = getUnitStats
		Unity.Entities.BufferFromEntity`1<ProjectM.DealDamageOnGameplayEvent> getDamageBuffer = displayClass.getDamageBuffer
		this.getUnitStats.m_Cache = m_Cache2
		  = displayClass.
		this.getDamageBuffer = getDamageBuffer
		this. = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CriticalStrikeSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Mathematics.Random random = this.random
		  = this.
		displayClass.random = random
		displayClass.getEntityCategory = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getOwner = this.getOwner
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getOwner.m_Cache
		displayClass.getOwner = getOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> getUnitStats = this.getUnitStats
		displayClass.getOwner.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getUnitStats.m_Cache
		displayClass.getUnitStats = getUnitStats
		Unity.Entities.BufferFromEntity`1<ProjectM.DealDamageOnGameplayEvent> getDamageBuffer = this.getDamageBuffer
		displayClass.getUnitStats.m_Cache = m_Cache2
		  = this.
		displayClass.getDamageBuffer = getDamageBuffer
		displayClass. = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CriticalStrikeSystem componentSystem, ProjectM.CriticalStrikeSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CriticalStrikeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000005D1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CriticalStrikeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


