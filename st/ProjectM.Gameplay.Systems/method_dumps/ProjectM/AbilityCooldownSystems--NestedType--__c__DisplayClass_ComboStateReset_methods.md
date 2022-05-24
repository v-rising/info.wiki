Type: <>c__DisplayClass_ComboStateReset


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityGroupResetComboState& resetComboState)

		ProjectM.AbilityGroupComboState item = .Item

		.set_Item()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void ReadFromDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> abilityGroupComboActiveToRemove = displayClass.abilityGroupComboActiveToRemove
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.abilityGroupComboActiveToRemove = abilityGroupComboActiveToRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void WriteToDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> abilityGroupComboActiveToRemove = this.abilityGroupComboActiveToRemove
		displayClass.serverTime = constant1
		displayClass.abilityGroupComboActiveToRemove = abilityGroupComboActiveToRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_1806A2A6E
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.AbilityGroupResetComboState abilityGroupResetComboState = .For(local5) //(Int32 i)
		local5 += 1

		INSN_1806A2A6E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCooldownSystems componentSystem, ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCooldownSystems componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityGroupComboState>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityGroupComboState_0 = constant9
		this._ComponentDataFromEntity_AbilityGroupComboState_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset/ProjectM.RunWithoutJobSystem_000001C8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset <>c__DisplayClass_ComboStateReset = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset>()
		return


