Type: <>c__DisplayClass_PositionInaccuracy_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void OriginalLambdaBody(ProjectM.AbilityIsCastingState& isCastingState)
		Unity.Entities.Entity ability = isCastingState.Ability

		System.Boolean boolean = this.HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if ( != 0)
		          = .
		        item2. = constant22
		          = .
		        item2. = 
		          = .
		        item2. = constant22
		          = .
		        item2. = 
		          = .
		        item2. = constant22
		          = .
		        item2. = 
		          = .
		        item2. = constant22
		        item2. = 
		          = .
		        item2. = constant24
		          = .
		        item2. = 
		          = .
		        item2. = constant24
		          = .
		        item2. = 
		          = .
		        item2. = constant24
		        item2. = 

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)
                    goto INSN_18471D1A6
                endif

		        ProjectM.Velocity item3 = .Item
		          = item3.

		        if (boolean2 == False)

		            if (boolean2 == False)

		                if (boolean2 == False)
		                else
		                    System.Int64 local12 = 1
		                endif
                        

		                if (local12 == 0)
                            goto INSN_18471D1A6
                        endif
		            endif
                    

		            T item4 = .Item
		              = .

		            ProjectM.AiUtility.SetAimInputs()
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0
		            this._ComponentDataFromEntity_Translation_3 = constant21
		            this._ComponentDataFromEntity_Translation_3 = 0

		            INSN_18471D1A6:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void ReadFromDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void WriteToDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityIsCastingState abilityIsCastingState = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	System.Void ScheduleTimeInitialize(ProjectM.AiCastAimModificationSystem componentSystem, ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiCastAimModificationSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityPositionInaccuracy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityPositionInaccuracy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityPositionInaccuracy_0 = constant14
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityInput_1 = constant18
		this._ComponentDataFromEntity_EntityInput_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Velocity_2 = constant22
		this._ComponentDataFromEntity_Velocity_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_3 = constant24
		this._ComponentDataFromEntity_Translation_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update/ProjectM.RunWithoutJobSystem_0000148D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update <>c__DisplayClass_PositionInaccuracy_Update = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update>()
		return


