Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.MinionBuffer>& minionBuffer)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = minionBuffer.Length

		ProjectM.MinionBuffer item = minionBuffer.Item

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
                goto INSN_181AD9C0A
            endif
		endif
        

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181AD9BE1
        endif

		ProjectM.SetMinionSpawnCooldownOnDeath item2 = .Item
		ProjectM.PrefabGUID local11 = item2.AbilityToSetOnCooldown

		System.Boolean boolean4 = ProjectM.AbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean4 == False)
            goto INSN_181AD9BE1
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_181AD9BE1
        endif

		T item4 = .Item
		  = .

		System.Boolean boolean5 = .TryGetSyncedEntity()

		if (boolean5 == False)
            goto INSN_181AD9BC7
        endif

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_181AD9BC7
        endif

		ProjectM.AbilityCooldownState item5 = .Item

		ProjectM.AbilityCooldownState item6 = .Item

		System.Single single = ProjectM.CooldownUtility.ResetCooldown()

		.set_Item()

		INSN_181AD9BC7:
		local4 += 1

		System.Int32 length3 = .Length

		INSN_181AD9BE1:

		.Add()

		minionBuffer.RemoveAt(length) //(Int32 index)

		INSN_181AD9C0A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RemoveDeadMinionsSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Mathematics.Random random = displayClass.random
		Unity.Collections.NativeList`1<Unity.Entities.Entity> minionRemovedList = displayClass.minionRemovedList
		this.random = random
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.minionRemovedList = minionRemovedList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RemoveDeadMinionsSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Mathematics.Random random = this.random
		Unity.Collections.NativeList`1<Unity.Entities.Entity> minionRemovedList = this.minionRemovedList
		displayClass.random = random
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		displayClass.minionRemovedList = minionRemovedList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RemoveDeadMinionsSystem componentSystem, ProjectM.RemoveDeadMinionsSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant23
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant27
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SetMinionSpawnCooldownOnDeath> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SetMinionSpawnCooldownOnDeath>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_SetMinionSpawnCooldownOnDeath_2 = constant30
		this._ComponentDataFromEntity_SetMinionSpawnCooldownOnDeath_2.m_Cache = m_Cache3

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AbilityStateBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AbilityStateBuffer_3 = constant33
		this. = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityCooldownState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityCooldownState_4 = constant37
		this._ComponentDataFromEntity_AbilityCooldownState_4.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownData> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AbilityCooldownData>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AbilityCooldownData_5 = constant41
		this._ComponentDataFromEntity_AbilityCooldownData_5.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000001CA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RemoveDeadMinionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


