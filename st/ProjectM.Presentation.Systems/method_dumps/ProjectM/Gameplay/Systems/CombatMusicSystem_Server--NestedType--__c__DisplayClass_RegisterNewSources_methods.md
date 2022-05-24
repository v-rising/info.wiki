Type: <>c__DisplayClass_RegisterNewSources


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Behaviours.BehaviourTreeState& behaviourTreeState, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer)
		ulong local4 = 0
		ulong local5 = 0

		if (constant9 != 8)

		    if (constant9 == 0x40000)
		    endif
            

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        System.Boolean boolean = this.HasComponent()

		        if (boolean != False)

		            Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		            System.Boolean boolean2 = ProjectM.Gameplay.Systems.CombatMusicShared.TryGetIndexOfElement()

		            if (boolean2 == False)

		                System.Int32 int32 = .Add()
		            endif
                    
		            local5 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CombatMusicSystem_Server componentSystem, ProjectM.Gameplay.Systems.CombatMusicSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CombatMusicSystem_Server componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CombatMusicListener_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CombatMusicListener_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CombatMusicListener_Shared_0 = constant12
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CombatMusicListener_SourceElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.CombatMusicListener_SourceElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_CombatMusicListener_SourceElement_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000010D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources <>c__DisplayClass_RegisterNewSources = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CombatMusicSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_RegisterNewSources>()
		return


