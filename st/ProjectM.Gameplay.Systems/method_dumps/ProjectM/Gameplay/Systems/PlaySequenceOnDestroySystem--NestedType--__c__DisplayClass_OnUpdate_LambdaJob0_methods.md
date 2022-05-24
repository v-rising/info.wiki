Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDestroy>& playSequenceOnDestroys)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PlacementDestroyData item = .Item

		    if (item == 6)
                goto INSN_180691D9A
            endif
		endif
        

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_180691C24
        endif

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_180691C24
        endif

		T item2 = .Item

		INSN_180691C24:

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_180691D7A
        endif

		T item3 = .Item

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_180691D7A
        endif

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_180691D7A
        endif

		Unity.Transforms.Rotation item4 = .Item
		  = item4.

		Unity.Transforms.Rotation item5 = .Item

		System.Int32 length = playSequenceOnDestroys.Length

		if (length <= 0)
            goto INSN_180691D7A
        endif

		ProjectM.PlaySequenceOnDestroy item6 = playSequenceOnDestroys.Item

		[instruction error - managed method being called is null]
		ProjectM.SequenceGUID local19 = item6.SequenceGuid

		System.Boolean boolean7 = this.TryGetValue()

		if (boolean7 == False)
            goto INSN_180691D65
        endif

		.Add()

		INSN_180691D65:
		local4 += 1

		System.Int32 length2 = playSequenceOnDestroys.Length

		INSN_180691D7A:

		INSN_180691D9A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/SequenceSpawns> newSequences = displayClass.newSequences
		this.newSequences = newSequences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/<>c__DisplayClass5_0& displayClass)
		displayClass.prefabMap = constant1
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/SequenceSpawns> newSequences = this.newSequences
		displayClass.newSequences = newSequences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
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

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem componentSystem, ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PlaySequenceOnDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlacementDestroyData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlacementDestroyData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlacementDestroyData_0 = constant15
		this._ComponentDataFromEntity_PlacementDestroyData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant19
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant23
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant25
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000015BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


