Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkId& networkId)
		ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		[instruction error - managed method being called is null]

		if ("When loading entities, a persistent NetworkId was outside the valid values: {0}:{1}" == 0)

		    System.Boolean boolean = this.Remove()

		    if (boolean == False)
		        System.Byte generation = networkId.Generation

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    System.Byte generation2 = networkId.Generation

		    System.String string2 = System.String.Format("When loading entities, a persistent NetworkId was outside the valid values: {0}:{1}", boolean, boolean) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    .set_Item()

		    System.Boolean boolean2 = .TryAdd()

		    if (boolean2 != False)
                goto INSN_181BF7AA7
            endif
		    System.Byte generation3 = networkId.Generation

		    System.String string3 = System.String.Format()

		    UnityEngine.Debug.LogError(string3) //(Object message)
		else

		    System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		    if (boolean3 == False)
		        ulong local24 = 0

		        [instruction error - managed method being called is null]

		        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		        if (boolean4 != False)

		            ProjectM.PrefabGUID item = .Item
		            System.Int32 local27 = item.GuidHash
		        endif
                

		        System.String string4 = System.String.Format("When loading entities, a persistent NetworkId was NetworkId.Empty which we thought would never happen. Entity: {0},{1}. PrefabGUID: {2}", boolean4, boolean4, boolean4) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogWarning(string4) //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashSet`1<System.Int32> freeIds = displayClass.freeIds
		this.freeIds = freeIds
		Unity.Collections.NativeList`1<System.Byte> idGenerations = displayClass.idGenerations
		this.idGenerations = idGenerations
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)
		displayClass.freeIds = constant1
		Unity.Collections.NativeList`1<System.Byte> idGenerations = this.idGenerations
		displayClass.idGenerations = idGenerations
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_181BF71AE
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)
		local5 += 1

		INSN_181BF71AE:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad componentSystem, ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupNetworkIdSystem_OnPersistenceLoad componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DestroyTag_0 = constant13
		this._ComponentDataFromEntity_DestroyTag_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant15
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Network.RunWithoutJobSystem_00002BB4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


