Type: <>c__DisplayClass_SetupAbilityTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    if (constant13 != 0)

		        if (constant13 != 0)

		            if (constant13 == 1)
		                ulong local7 = 0

		                if ( > local7)

		                    System.Boolean boolean2 = .HasComponent()

		                    if (boolean2 != False)
		                        Unity.Collections.NativeArray`1<ProjectM.EntityOwner> buffOwners = this.buffOwners

		                        [instruction error - managed method being called is null]

		                        if (boolean2 != False)

		                            ProjectM.EntityOwner item2 = buffOwners.Item
		                        endif
                                
		                        local7 += 1
		                        local7 += 8
		                        System.Int32 0 = 0
		                    else
		                        ulong local15 = 0

		                        if ( <= local15)
                                    goto INSN_1810C5567
                                endif
		                        Unity.Collections.NativeArray`1<ProjectM.EntityOwner> buffOwners2 = this.buffOwners

		                        [instruction error - managed method being called is null]

		                        if (item != 0)
		                            Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> buffGuids = this.buffGuids

		                            [instruction error - managed method being called is null]

		                            if (buffGuids == 0)
		                            endif
                                    
		                            local15 += 1
		                            local15 += 8
		                            local15 += 4
		                        else

		                            System.Boolean boolean3 = this.HasComponent()

		                            if (boolean3 != False)

		                                T item3 = this.Item
		                            endif
                                    

		                            [instruction error - managed method being called is null]
		                              = .
		                        endif
                                

		                        .set_Item()
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Interactor> getInteractor = displayClass.getInteractor
		Unity.Entities.LookupCache m_Cache = displayClass.getInteractor.m_Cache
		this.getInteractor = getInteractor
		Unity.Collections.NativeArray`1<ProjectM.EntityOwner> buffOwners = displayClass.buffOwners
		this. = m_Cache
		this.buffOwners = buffOwners
		Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> buffGuids = displayClass.buffGuids
		this.buffGuids = buffGuids
		Unity.Collections.NativeArray`1<ProjectM.Buff> buffs = displayClass.buffs
		this.buffs = buffs
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> buffEntities = displayClass.buffEntities
		this.buffEntities = buffEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void WriteToDisplayClass(ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getInteractor = constant1
		Unity.Collections.NativeArray`1<ProjectM.EntityOwner> buffOwners = this.buffOwners
		displayClass.getInteractor.m_Cache = 
		displayClass.buffOwners = buffOwners
		Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> buffGuids = this.buffGuids
		displayClass.buffGuids = buffGuids
		Unity.Collections.NativeArray`1<ProjectM.Buff> buffs = this.buffs
		displayClass.buffs = buffs
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> buffEntities = this.buffEntities
		displayClass.buffEntities = buffEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared componentSystem, ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastStarted_SetupAbilityTargetSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityTarget_0 = constant12
		this._ComponentDataFromEntity_AbilityTarget_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BuffCategory> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.BuffCategory>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_BuffCategory_1 = constant14
		this._ComponentDataFromEntity_BuffCategory_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget/ProjectM.RunWithoutJobSystem_0000005C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget <>c__DisplayClass_SetupAbilityTarget = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastStarted_SetupAbilityTargetSystem_Shared/ProjectM.<>c__DisplayClass_SetupAbilityTarget>()
		return


