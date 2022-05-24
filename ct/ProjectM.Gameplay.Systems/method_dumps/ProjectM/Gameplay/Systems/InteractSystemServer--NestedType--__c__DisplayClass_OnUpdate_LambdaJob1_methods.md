Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity character, ProjectM.AbilityBar_Shared& abilityBar_Shared, ProjectM.Interactor& interactor, ProjectM.EntityInput& entityInput)
		ulong local6 = 0
		 += 80
		System.Int32 1 = 1

		System.Boolean isInputPressed = .IsInputPressed(1) //(InputFlag flag)

		if (isInputPressed != False)

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
		        Unity.Entities.Entity target = interactor.Target

		        System.Boolean boolean = this.ValidateCanInteractWith(character, target) //(Entity owner, Entity target)

		        if (boolean != False)

		            Unity.Entities.DynamicBuffer`1<T> item = this.Item

		            System.Int32 length = this.Length

		            if (length > 0)

		                T item2 = this.Item

		                [instruction error - managed method being called is null]

		                if (item2 != 0)

		                    System.Boolean boolean2 = this.CanUseInteractAbility()

		                    if (boolean2 != False)
                                goto INSN_181B3E5DC
                            endif
		                endif
                        
		                local6 += 1

		                System.Int32 length2 = this.Length

		                INSN_181B3E5DC:
		                ProjectM.PrefabGUID interactAbilityGuid = interactor.InteractAbilityGuid
		                abilityBar_Shared.ForceCastGroup = interactAbilityGuid
		                  = this.

		                System.Boolean boolean3 = ProjectM.AbilityUtilitiesServer.TryGetAbilityGroupState()

		                if (boolean3 != False)
                            goto INSN_181B3E667
                        endif

		                .Add()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractSystemServer/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.InteractAbilityBuffer> getInteractAbilities = displayClass.getInteractAbilities
		  = displayClass.
		this.getInteractAbilities = getInteractAbilities
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer = displayClass.getAbilityGroupSlotBuffer
		this.getAbilityGroupSlotBuffer = getAbilityGroupSlotBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = displayClass.getAbilityGroupSlot
		this.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.InteractSystemServer/InstantiateAbilityForCharacter> abilitiesNeededToInstantiate = displayClass.abilitiesNeededToInstantiate
		this.getAbilityGroupSlot.m_Cache = m_Cache
		this.abilitiesNeededToInstantiate = abilitiesNeededToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractSystemServer/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.InteractAbilityBuffer> getInteractAbilities = this.getInteractAbilities
		  = this.
		displayClass.getInteractAbilities = getInteractAbilities
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer = this.getAbilityGroupSlotBuffer
		displayClass.getAbilityGroupSlotBuffer = getAbilityGroupSlotBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = this.getAbilityGroupSlot
		displayClass.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.InteractSystemServer/InstantiateAbilityForCharacter> abilitiesNeededToInstantiate = this.abilitiesNeededToInstantiate
		displayClass.getAbilityGroupSlot.m_Cache = m_Cache
		displayClass.abilitiesNeededToInstantiate = abilitiesNeededToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Interactor> runtime_interactor = runtimes.runtime_interactor
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityBar_Shared abilityBar_Shared = .For(local5) //(Int32 i)

		    ProjectM.Interactor interactor = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractSystemServer componentSystem, ProjectM.Gameplay.Systems.InteractSystemServer/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractSystemServer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000152B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


