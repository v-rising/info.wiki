Type: <>c__DisplayClass_ValidateInteractorsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpellTarget& interactTarget, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0
		ulong local5 = 0

		if (interactTarget.IsInteractableSpell != local4)

		    if (interactTarget.DestroyIfNotInteractable != local4)

		        System.Boolean boolean = this.HasComponent<ProjectM.Interactable>()

		        if (boolean == False)
                    goto INSN_181B41DF2
                endif

		        System.Boolean boolean2 = this.ValidateCanInteractWith()

		        if (boolean2 == False)
                    goto INSN_181B41DD5
                endif

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		        if (boolean3 != False)

		            T item = .Item

		            System.Boolean boolean4 = .TryGetSyncedEntity()

		            if (boolean4 != False)

		                System.Boolean boolean5 = .HasComponent()

		                if (boolean5 == False)

		                    ProjectM.Shared.DestroyUtility.Destroy()
		                else

		                    ProjectM.PrefabGUID item2 = .Item
		                    System.Int32 local17 = item2.GuidHash

		                    Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> buffer = .GetBuffer<ProjectM.InteractAbilityBuffer>()

		                    System.Int32 length = .Length

		                    if (length > 0)

		                        T item3 = .Item

		                        [instruction error - managed method being called is null]

		                        if (item3 != 0)

		                            System.Boolean boolean6 = this.CanUseInteractAbility()

		                            if (boolean6 != False)
                                        goto INSN_181B41DA4
                                    endif
		                        endif
                                
		                        local5 += 1

		                        System.Int32 length2 = .Length
		                    endif
                            

		                    ProjectM.Shared.DestroyUtility.Destroy()

		                    INSN_181B41DA4:
		                endif
                        
		            endif
                    
		            return

		            INSN_181B41DD5:

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_181B41DF2:

		            ProjectM.Shared.DestroyUtility.Destroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass13_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass13_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer componentSystem, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass13_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractValidateAndStopSystemServer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityOwner_0 = constant13
		this._ComponentDataFromEntity_AbilityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant15
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000150F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob <>c__DisplayClass_ValidateInteractorsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob>()
		return


