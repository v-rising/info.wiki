Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    System.Single change = statChangeEvent.Change
		    ulong local3 = 0

		    if (change < local3)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        System.Boolean boolean = this.HasComponent(source) //(Entity entity)

		        if (boolean != False)
		            Unity.Entities.Entity source2 = statChangeEvent.Source

		            ProjectM.EntityOwner item = this.Item

		            System.Boolean boolean2 = .ContainsKey(item) //(TKey key)

		            if (boolean2 != False)
		                Unity.Entities.Entity entity = statChangeEvent.Entity

		                System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		                if (boolean3 != False)

		                    T item2 = .Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    if (boolean3 == False)

		                        System.Single item3 = .Item
		                        statChangeEvent.Change = item3
		                    endif
                            
		                endif
                        
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.FirstStrikeDamageSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> firstStrikeOwners = displayClass.firstStrikeOwners
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getHealth.m_Cache
		this.firstStrikeOwners = firstStrikeOwners
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth = displayClass.getHealth
		this.getHealth = getHealth
		this.getHealth.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.FirstStrikeDamageSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getEntityOwner = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> firstStrikeOwners = this.firstStrikeOwners
		displayClass.getEntityOwner.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getHealth.m_Cache
		displayClass.firstStrikeOwners = firstStrikeOwners
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth = this.getHealth
		displayClass.getHealth = getHealth
		displayClass.getHealth.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.FirstStrikeDamageSystem componentSystem, ProjectM.FirstStrikeDamageSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FirstStrikeDamageSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_0000076D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FirstStrikeDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


