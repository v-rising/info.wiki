Type: <>c__DisplayClass_RemoveSourcesAndSetSharedData


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CombatMusicListener_Shared& shared, Unity.Entities.DynamicBuffer`1<ProjectM.CombatMusicListener_SourceElement>& sourceBuffer)
		ulong local4 = 0

		System.Int32 length = sourceBuffer.Length

		T item = .Item

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        System.Boolean boolean3 = ProjectM.AggroUtility.Contains()

		        if (boolean3 == False)

		            sourceBuffer.RemoveAt(length) //(Int32 index)
		        endif
                

		        System.Int32 length2 = sourceBuffer.Length
		        ulong local14 = 0

		        [instruction error - managed method being called is null]
		        shared.UnitPrefabGuid = length2

		        if (local4 == 0)
                    goto INSN_1821F9271
                endif
		        shared.PlayOutro = True
		        return
		    endif
            

		    sourceBuffer.RemoveAt(length) //(Int32 index)

		    System.Int32 length3 = sourceBuffer.Length

		    if (length3 == 0)

		        T item3 = .Item
		          = .

		        System.Boolean isAllies = this.IsAllies()

		        if (isAllies == False)
                    goto INSN_1821F9138
                endif
		    endif
            

		    sourceBuffer.RemoveAt(length) //(Int32 index)

		    T item4 = .Item

		    ProjectM.PrefabGUID item5 = .Item
		    shared.UnitPrefabGuid = item5
		    shared.PlayOutro = False

		    INSN_1821F9271:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.CombatMusicListener_SourceElement> runtime_sourceBuffer = runtimes.runtime_sourceBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.CombatMusicListener_Shared combatMusicListener_Shared = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CombatMusicSystem_Server componentSystem, ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CombatMusicSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant14
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant17
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_2 = constant19
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00000116$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData <>c__DisplayClass_RemoveSourcesAndSetSharedData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveSourcesAndSetSharedData>()
		return


