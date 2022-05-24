Type: <>c__DisplayClass_InteractEventJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Interactor& interactor, ProjectM.EntityAimData& aimData, ProjectM.AbilityBar_Client& abilityBarClient, Unity.Transforms.Translation& translation)
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = ProjectM.AbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local8) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull != 0)

		            System.Boolean isPreCasting = local8.IsPreCasting()

		            if (isPreCasting != False)
                        goto INSN_181B327DD
                    endif
		        endif
                

		        Unity.Entities.Entity closestInteractable = .GetClosestInteractable(entity, aimData, interactor) //(Entity interactorEntity, EntityAimData& aimData, Interactor& interactor)
		        ulong local17 = 0
		        Unity.Entities.Entity target = interactor.Target
		        interactor.PreviousTarget = target

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (target == 0)
                    goto INSN_181B327C8
                endif

		        System.Boolean boolean3 = .HasComponent(closestInteractable) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181B327C8
                endif

		        System.Boolean boolean4 = .HasComponent(closestInteractable) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181B327C8
                endif

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_181B32790
                endif

		        T item2 = .Item

		        System.Boolean boolean5 = .CanUseInteractAbility()

		        if (boolean5 != False)
                    goto INSN_181B3278B
                endif
		        local8 += 1

		        System.Int32 length2 = .Length

		        INSN_181B3278B:

		        INSN_181B32790:
		        ulong local30 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (length2 == 0)
                    goto INSN_181B327C8
                endif
		        interactor.Target = closestInteractable

		        ProjectM.Network.NetworkId item3 = .Item
		        interactor.TargetNetworkId = item3
		        interactor.InteractAbilityGuid = local26

		        INSN_181B327C8:
		        ulong local33 = 0
		        interactor.Target = local33
		        interactor.TargetNetworkId = local33
		        interactor.InteractAbilityGuid = local33

		        INSN_181B327DD:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient/<>c__DisplayClass10_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> getNetworkId = displayClass.getNetworkId
		Unity.Entities.LookupCache m_Cache = displayClass.getNetworkId.m_Cache
		this.getNetworkId = getNetworkId
		Unity.Entities.BufferFromEntity`1<ProjectM.InteractAbilityBuffer> getInteractAbilities = displayClass.getInteractAbilities
		this.getNetworkId.m_Cache = m_Cache
		  = displayClass.
		this.getInteractAbilities = getInteractAbilities
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient/<>c__DisplayClass10_0& displayClass)
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> getNetworkId = this.getNetworkId
		Unity.Entities.LookupCache m_Cache = this.getNetworkId.m_Cache
		displayClass.getNetworkId = getNetworkId
		Unity.Entities.BufferFromEntity`1<ProjectM.InteractAbilityBuffer> getInteractAbilities = this.getInteractAbilities
		displayClass.getNetworkId.m_Cache = m_Cache
		  = this.
		displayClass.getInteractAbilities = getInteractAbilities
		displayClass. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityAimData> runtime_aimData = runtimes.runtime_aimData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Interactor interactor = .For(local5) //(Int32 i)

		    ProjectM.EntityAimData entityAimData = .For(local5) //(Int32 i)

		    ProjectM.AbilityBar_Client abilityBar_Client = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractSystemClient componentSystem, ProjectM.Gameplay.Systems.InteractSystemClient/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractSystemClient componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityGroupState>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityGroupState_0 = constant10
		this._ComponentDataFromEntity_AbilityGroupState_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000014D9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob <>c__DisplayClass_InteractEventJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractSystemClient/ProjectM.Gameplay.Systems.<>c__DisplayClass_InteractEventJob>()
		return


