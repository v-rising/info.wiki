Type: <>c__DisplayClass_DebugLogDisabledEntitiesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>(entityManager, entity, local2) //(EntityManager entityManager, Entity entity, T& component)
		System.Object[] local6 = new System.Object[5]

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		if (debugName != 0)

		    if (debugName == 0)
                goto INSN_1847520ED
            endif
		endif
        
		local6[0] = debugName

		if (debugName == 0)
            goto INSN_184751F51
        endif

		if (debugName == 0)
            goto INSN_18475210D
        endif

		INSN_184751F51:
		local6[1] = debugName

		if (entity == 0)
            goto INSN_184751FA6
        endif

		if (entity == 0)
            goto INSN_18475212D
        endif

		INSN_184751FA6:
		local6[2] = entity

		if (local11 == 0)
            goto INSN_184751FF8
        endif

		if (local11 == 0)
            goto INSN_18475214D
        endif

		INSN_184751FF8:
		local6[3] = local11

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		System.String entityInfo = debug.GetEntityInfo(entity) //(Entity entity)

		if (entityInfo == 0)
            goto INSN_18475206C
        endif

		if (entityInfo == 0)
            goto INSN_18475216D
        endif

		INSN_18475206C:
		local6[4] = entityInfo

		System.String string = System.String.Format("Found entity {0} (Id: {1}:{2} Prefab: {3}) that has DisabledDueToNoPlayersInRange but isn't Disabled. This should not happen! EntityInfo: {4}", local6) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)

		.Enqueue(entity) //(T value)
		return
		throw new System.NullReferenceException()

		INSN_1847520ED:

		INSN_18475210D:

		INSN_18475212D:

		INSN_18475214D:

		INSN_18475216D:



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void ReadFromDisplayClass(ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeQueue`1/ParallelWriter<Unity.Entities.Entity> enableEntitiesWriter = displayClass.enableEntitiesWriter
		this.enableEntitiesWriter = enableEntitiesWriter
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void WriteToDisplayClass(ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeQueue`1/ParallelWriter<Unity.Entities.Entity> enableEntitiesWriter = this.enableEntitiesWriter
		displayClass.enableEntitiesWriter = enableEntitiesWriter
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	System.Void ScheduleTimeInitialize(ProjectM.DisableWhenNoPlayersInRangeSystem componentSystem, ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob <>c__DisplayClass_DebugLogDisabledEntitiesJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob>()
		return


