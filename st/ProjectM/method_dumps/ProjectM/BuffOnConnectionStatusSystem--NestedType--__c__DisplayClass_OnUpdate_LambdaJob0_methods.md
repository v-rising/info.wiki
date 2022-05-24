Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.BuffOnConnectionStatusElement>& buffer)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.ControlledBy item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)
		    else
		    endif
            

		    if (local4 != 0)
                goto INSN_18471463F
            endif

		    INSN_18471463F:

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1847147C2
            endif

		    ProjectM.BuffOnConnectionStatusElement item2 = .Item
		    ProjectM.PrefabGUID local14 = item2.BuffPrefabGuid

		    System.Boolean boolean5 = ProjectM.BuffUtility.TryGetBuff()

		    if ( != 1)
                goto INSN_184714785
            endif

		    if (boolean4 != False)
                goto INSN_184714785
            endif

		    if (boolean5 != False)
                goto INSN_18471479D
            endif
		    ProjectM.PrefabGUID local17 = item2.BuffPrefabGuid

		    System.Boolean boolean6 = .TryGetValue()

		    if (boolean6 == False)
                goto INSN_184714733
            endif
		    ulong local19 = 0

		    ..ctor(entity, local14) //(T1 item1, T2 item2)

		    .Add()

		    INSN_184714733:

		    System.String string = System.String.Format("Entity prefab was not found! Hash: {0}", local19) //(String format, Object arg0)
		    ulong local22 = 0

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184714785:

		    if (string == 0)
                goto INSN_18471479D
            endif

		    .Add(local22) //(T& value)

		    INSN_18471479D:
		    local11 += 1

		    System.Int32 length2 = .Length

		    INSN_1847147C2:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BuffOnConnectionStatusSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.prefabLookupMap = prefabLookupMap
		Unity.Collections.NativeList`1<System.ValueTuple`2<Unity.Entities.Entity,Unity.Entities.Entity>> toInstantiate = displayClass.toInstantiate
		this.toInstantiate = toInstantiate
		Unity.Collections.NativeList`1<Unity.Entities.Entity> toDestroy = displayClass.toDestroy
		this.toDestroy = toDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BuffOnConnectionStatusSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.entityManager = constant1
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Collections.NativeList`1<System.ValueTuple`2<Unity.Entities.Entity,Unity.Entities.Entity>> toInstantiate = this.toInstantiate
		displayClass.toInstantiate = toInstantiate
		Unity.Collections.NativeList`1<Unity.Entities.Entity> toDestroy = this.toDestroy
		displayClass.toDestroy = toDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BuffOnConnectionStatusSystem componentSystem, ProjectM.BuffOnConnectionStatusSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffOnConnectionStatusSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ControlledBy_0 = constant15
		this._ComponentDataFromEntity_ControlledBy_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant19
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.IsConnected> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.IsConnected>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_IsConnected_2 = constant23
		this._ComponentDataFromEntity_IsConnected_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Dead_3 = constant25
		this._ComponentDataFromEntity_Dead_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000797$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BuffOnConnectionStatusSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


