Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local5 = item.GuidHash
		endif
        

		Unity.Entities.Entity entity = .FindTopLevelParent(entity) //(Entity entity)

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1802177D8
        endif

		ProjectM.PrefabGUID item2 = .Item
		System.Int32 local10 = item2.GuidHash

		INSN_1802177D8:
		System.Object[] local11 = new System.Object[4]

		if (local11 == 0)
            goto INSN_18021782A
        endif

		if (local11 == 0)
            goto INSN_1802179AC
        endif

		INSN_18021782A:
		local11[0] = local11
		ProjectM.LoadToTargetWorld loadToTargetWorld = this.loadToTargetWorld

		if (loadToTargetWorld == 0)
            goto INSN_18021787C
        endif

		if (loadToTargetWorld == 0)
            goto INSN_1802179CC
        endif

		INSN_18021787C:
		local11[1] = loadToTargetWorld

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		System.String entityInfo = debug.GetEntityInfo(entity) //(Entity entity)

		if (entityInfo == 0)
            goto INSN_1802178F0
        endif

		if (entityInfo == 0)
            goto INSN_1802179EC
        endif

		INSN_1802178F0:
		local11[2] = entityInfo

		if (local19 == 0)
            goto INSN_18021793F
        endif

		if (local19 == 0)
            goto INSN_180217A0C
        endif

		INSN_18021793F:
		local11[3] = local19

		System.String string = System.String.Format("Found prefab that was disabled in ProcessAfterLoad. TopLevelParentPrefabGUID: {0} WorldType: {1} EntityInfo: {2} PrefabGUID: {3}.", local11) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1802179AC:

		INSN_1802179CC:

		INSN_1802179EC:

		INSN_180217A0C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.DisabledPrefabDebugLogSystem/<>c__DisplayClass1_0& displayClass)
		this.<>4__this = constant1
		ProjectM.LoadToTargetWorld loadToTargetWorld = displayClass.loadToTargetWorld
		this.loadToTargetWorld = loadToTargetWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.DisabledPrefabDebugLogSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.LoadToTargetWorld loadToTargetWorld = this.loadToTargetWorld
		displayClass.loadToTargetWorld = loadToTargetWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.DisabledPrefabDebugLogSystem componentSystem, ProjectM.Network.DisabledPrefabDebugLogSystem/<>c__DisplayClass1_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.DisabledPrefabDebugLogSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


