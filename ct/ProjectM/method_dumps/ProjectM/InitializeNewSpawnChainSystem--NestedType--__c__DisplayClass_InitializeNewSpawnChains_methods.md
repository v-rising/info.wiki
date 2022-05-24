Type: <>c__DisplayClass_InitializeNewSpawnChains


	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnChainData/ActiveChildElement& activeChainElement, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.PrefabGUID& prefabGUID, ProjectM.SpawnChainData/SpawnChainConstants& chainConstants)

		ProjectM.SpawnChainBlobAsset value = .Value

		if (constant16 < )
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		    activeChainElement.ActiveEntity = value

		    ProjectM.SpawnChainBlobAsset/ChainElement item = value.Item

		    if (item.UseAutoTransition != False)
		        ulong local11 = 0
		          = item.

		        ..ctor()
		    else
		        ulong local13 = 0
		    endif
            

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean == False)
                goto INSN_1819683DA
            endif

		    if (item.UseAutoTransition == False)
                goto INSN_18196831B
            endif

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18196831B
            endif

		    ProjectM.AutoChainInstanceData item2 = .Item

		    if (boolean2 <= False)
                goto INSN_18196831B
            endif
		      = item.

		    System.Double timePassed = ProjectM.SpawnChainUtility.GetTimePassed()

		    INSN_18196831B:
		      = translation.

		    ProjectM.SpawnChainTransitionSystem.SpawnChainPrefabInstance()
		    return

		    INSN_1819683DA:

		    System.String string = System.String.Format("SpawnChain Error - Missing Prefab for ChainElementIndex {0}, GuidHash {1}. It did not exist in PrefabLookupMap", local13, local13) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		System.String string2 = System.String.Format("SpawnChain Error - ActiveChainElement.ChainElementIndex {0} was out of range for GuidHash {1}. Did we load data from a version that doesn't match this version?", value, value) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string2) //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void ReadFromDisplayClass(ProjectM.InitializeNewSpawnChainSystem/<>c__DisplayClass6_0& displayClass)
		System.Double local2 = displayClass.serverElapsedSeconds
		System.Int32 local3 = displayClass.transitionDatas.GetNetworkedSpawnChainChild.m_TypeIndex
		this.serverElapsedSeconds = local2
		this.prefabLookupMap = constant1
		EntityCommandBufferSafe local4 = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = local4
		ProjectM.SpawnChainTransitionSystem/TransitionDatas local5 = displayClass.transitionDatas
		this.transitionDatas = local5



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void WriteToDisplayClass(ProjectM.InitializeNewSpawnChainSystem/<>c__DisplayClass6_0& displayClass)
		System.Double local2 = this.serverElapsedSeconds
		System.Int32 local3 = this.transitionDatas.GetNetworkedSpawnChainChild.m_TypeIndex
		displayClass.serverElapsedSeconds = local2
		displayClass.prefabLookupMap = constant1
		EntityCommandBufferSafe local4 = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = local4
		ProjectM.SpawnChainTransitionSystem/TransitionDatas local5 = this.transitionDatas
		displayClass.transitionDatas = local5



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.PrefabGUID> runtime_prefabGUID = runtimes.runtime_prefabGUID
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnChainData/ActiveChildElement activeChildElement = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    ProjectM.SpawnChainData/SpawnChainConstants spawnChainConstants = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	System.Void ScheduleTimeInitialize(ProjectM.InitializeNewSpawnChainSystem componentSystem, ProjectM.InitializeNewSpawnChainSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InitializeNewSpawnChainSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AutoChainInstanceData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AutoChainInstanceData_0 = constant10
		this._ComponentDataFromEntity_AutoChainInstanceData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains/ProjectM.RunWithoutJobSystem_0000181A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains <>c__DisplayClass_InitializeNewSpawnChains = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains>()
		return


