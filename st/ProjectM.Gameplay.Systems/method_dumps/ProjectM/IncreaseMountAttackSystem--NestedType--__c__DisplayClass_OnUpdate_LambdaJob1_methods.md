Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    System.Single change = statChangeEvent.Change
		    ulong local3 = 0

		    if (change < local3)
		        Unity.Entities.Entity entity = statChangeEvent.Entity

		        System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		        if (boolean != False)
		            Unity.Entities.Entity entity2 = statChangeEvent.Entity

		            ProjectM.EntityCategory item = this.Item

		            if (item == 1)
                        goto INSN_180662014
                    endif
		        endif
                
		        Unity.Entities.Entity source = statChangeEvent.Source

		        System.Boolean boolean2 = .HasComponent(source) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_18066200C
                endif
		        Unity.Entities.Entity source2 = statChangeEvent.Source

		        ProjectM.EntityOwner item2 = .Item

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_180662004
                endif

		        T item3 = .Item
		        ulong local14 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item3 == 0)
                    goto INSN_180662004
                endif

		        System.Boolean boolean4 = .ContainsKey(item2) //(TKey key)

		        if (boolean4 == False)
                    goto INSN_180662004
                endif

		        System.Single item4 = .Item
		        statChangeEvent.Change = item4

		        INSN_180662004:

		        INSN_18066200C:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = displayClass.getEntityCategory
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityCategory.m_Cache
		this.getEntityCategory = getEntityCategory
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getOwner = displayClass.getOwner
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getOwner.m_Cache
		this.getOwner = getOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> getMounted = displayClass.getMounted
		this.getOwner.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getMounted.m_Cache
		this.getMounted = getMounted
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> mountIncreasedDamageOwners = displayClass.mountIncreasedDamageOwners
		this.getMounted.m_Cache = m_Cache3
		this.mountIncreasedDamageOwners = mountIncreasedDamageOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getEntityCategory = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getOwner = this.getOwner
		displayClass.getEntityCategory.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getOwner.m_Cache
		displayClass.getOwner = getOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> getMounted = this.getMounted
		displayClass.getOwner.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getMounted.m_Cache
		displayClass.getMounted = getMounted
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> mountIncreasedDamageOwners = this.mountIncreasedDamageOwners
		displayClass.getMounted.m_Cache = m_Cache2
		displayClass.mountIncreasedDamageOwners = mountIncreasedDamageOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.IncreaseMountAttackSystem componentSystem, ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IncreaseMountAttackSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000007BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


