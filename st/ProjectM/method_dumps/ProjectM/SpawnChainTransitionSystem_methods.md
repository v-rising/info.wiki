Type: SpawnChainTransitionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void OnCreate()

		System.Type type = base.GetType()

		System.String name = type.Name

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		this._SystemName = constant13
		  = fixedString64.
		this. = 
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this._SystemName.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		ulong local8 = 0
		this._SystemName.bytes.offset0032.byte0014 = byte00142
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local9 = 0
		this._ChainsToProcess = local8
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._SpawnChainTransitionResults = local9

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant24
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTime = constant27

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._SpawnChainDebugEnabled = constant30

		this.OnCreateSystem()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		base.Update()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void OnCreateSystem()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void OnDestroySystem()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void UpdateSpawnChainTransitions(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)
		ulong local5 = 0

		.Complete()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        
		Unity.Collections.FixedString64 _SystemName = this._SystemName
		  = this.
		System.Byte byte0014 = this._SystemName.bytes.offset0016.byte0014
		System.Byte byte00142 = this._SystemName.bytes.offset0032.byte0014

		System.Boolean boolean2 = .HasSingleton()

		if (boolean2 == False)
            goto INSN_1847E6A3C
        endif

		this.PrintTransitions()

		INSN_1847E6A3C:

		.Clear()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _ChainsToProcess = this._ChainsToProcess

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>EnqueueTransitionEvents_entityQuery = this.<>EnqueueTransitionEvents_entityQuery
		ulong local29 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1847E6ABF
        endif
		 += 8

		INSN_1847E6ABF:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>EnqueueTransitionEvents_profilerMarker = this.<>EnqueueTransitionEvents_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents>()
		ulong local34 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (<>EnqueueTransitionEvents_entityQuery != 0)
            goto INSN_1847E6F6C
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		.DestroyEntity()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.TileModel> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Tiles.TileModel>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainChild> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.SpawnChainChild>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/SpawnChainConstants> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/SpawnChainConstants>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/SpawnChainInstance> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/SpawnChainInstance>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/ActiveChildElement> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/ActiveChildElement>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.AutoChainInstanceData>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RandomizedSpawnChainChild> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.RandomizedSpawnChainChild>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RandomizedSpawnChain> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.RandomizedSpawnChain>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlacementDestroyData> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.PlacementDestroyData>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetworkedSpawnChainChild> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.NetworkedSpawnChainChild>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformIndex> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.StaticTransformIndex>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache

		ProjectM.CastleBuilding.Placement.FullPlacementJobData fullPlacementJobData = .CreateFullJobData()
		Unity.Collections.FixedList512`1<ProjectM.VBloodUnitSetting/StructData> overrideVBloodUnitSettings = fullPlacementJobData.ServerGameBalanceSettings.OverrideVBloodUnitSettings
		ulong local89 = 0
		System.Int32 constant97 = 1
		ulong local90 = 0

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ApplyPlacementResult", {'constant97' (constant value of type System.UInt16)}, local89, local90) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local92 = 0
		System.Int32 constant99 = 1
		ulong local93 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetPlacementResult", {'constant99' (constant value of type System.UInt16)}, local92, local93) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)

		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnChainData/QueuedTransitionRequests> bufferFromEntity = .GetBufferFromEntity<ProjectM.SpawnChainData/QueuedTransitionRequests>()
		  = bufferFromEntity.

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency = .Dependency

		.ScheduleTimeInitialize()

		.set_Dependency()

		Unity.Jobs.JobHandle dependency2 = .Dependency
		return
		throw new System.NullReferenceException()

		INSN_1847E6F6C:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void PrintTransitions(Unity.Collections.NativeList`1<ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo> transitions)

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		ulong local5 = 0

		System.Int32 length = transitions.Length

		if (length > 0)

		    ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo item = transitions.Item
		    ulong local9 = 0

		    System.String string = System.String.Format("SpawnChain Transition {0}.
            Prefab Name: ", item) //(String format, Object arg0)

		    System.String prefabName = this.GetPrefabName(existingSystem, local9) //(PrefabCollectionSystem prefabCollection, Entity entity)
		    ulong local13 = 0

		    System.String string2 = System.String.Concat(string, prefabName) //(String str0, String str1)

		    if ( == 0)

		        System.String prefabName2 = this.GetPrefabName(existingSystem, local13) //(PrefabCollectionSystem prefabCollection, Entity entity)

		        System.String string3 = System.String.Concat("SpawnChain Transition Failed.
                Prefab Name: ", prefabName2) //(String str0, String str1)

		        System.String string4 = System.String.Format("
                BLOCKED! Reason {0}
                Blocked By: ", string3) //(String format, Object arg0)
		        ulong local21 = 0

		        System.String string5 = System.String.Concat(string3, string4) //(String str0, String str1)

		        System.String prefabName3 = this.GetPrefabName(existingSystem, local21) //(PrefabCollectionSystem prefabCollection, Entity entity)

		        System.String string6 = System.String.Concat(string5, prefabName3) //(String str0, String str1)

		        if ( == 0)

		            UnityEngine.Color yellow = UnityEngine.Color.yellow
		        else

		            UnityEngine.Color green = UnityEngine.Color.green
		        endif
                

		        UnityEngine.Debug.Log(string2) //(Object message)

		        [instruction error - managed method being called is null]
		        ulong local33 = 0

		        ProjectM.StunDebug.StunDebug.DrawStringOneShot()
		        local5 += 1

		        System.Int32 length2 = transitions.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.String GetPrefabName(ProjectM.PrefabCollectionSystem prefabCollection, Unity.Entities.Entity entity)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 == 0)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = this.HasComponent<ProjectM.PrefabGUID>(local7) //(Entity entity)
		    ulong local10 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    if (boolean == False)

		        System.Boolean boolean2 = this.HasComponent<ProjectM.Terrain.TerrainTag>(local10) //(Entity entity)

		        if (boolean2 != False)
		            ulong local13 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<ProjectM.Terrain.ChunkSceneId>(local13) //(Entity entity)

		            if (boolean3 != False)
		                ulong local16 = 0

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                ProjectM.Terrain.ChunkSceneId componentData = this.GetComponentData<ProjectM.Terrain.ChunkSceneId>(local16) //(Entity entity)

		                System.String string = .ToString()

		                System.String string2 = System.String.Format("Baked Terrain Prefab (Chunk: {0}, Entity {1})", componentData, string) //(String format, Object arg0, Object arg1)
		            else

		                System.String string3 = this.ToString()

		                System.String string4 = System.String.Concat("Non-Prefab (", string3, ")") //(String str0, String str1, String str2)
		            else

		                ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(local10) //(Entity entity)
		                System.Int32 local28 = componentData2.GuidHash
		                System.Int32 local30 = componentData2.GuidHash

		                System.Boolean boolean4 = this.TryGetValue()

		                if (boolean4 == False)
		                    ulong local32 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    System.String string5 = local28.ToString()

		                    if (boolean4 == False)

		                        System.String string6 = System.String.Concat("Unknown (", string5, ")") //(String str0, String str1, String str2)
		                    else

		                        System.String string7 = System.String.Concat("PrefabGUID.Empty (", string5, ")") //(String str0, String str1, String str2)
		                    else

		                        System.String string8 = this.ToString()

		                        System.String string9 = this.ToString()

		                        System.String string10 = System.String.Concat(string8, " (", string9, ")") //(String str0, String str1, String str2, String str3)
		                    else
		                    endif
                            
		                    return "Entity.Null"
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	static System.Void SpawnChainPrefabInstance(Unity.Entities.Entity spawnChain, Unity.Entities.Entity prefabEntity, System.Int32 prefabChainElementIndex, Unity.Mathematics.float3 translation, Unity.Mathematics.quaternion rotation, EntityCommandBufferSafe spawnCommandBuffer, System.Nullable`1<ProjectM.AutoChainTransitionConstants> autoChainElementConstants, System.Double forwardedAutoChainTransitionSurplus, ProjectM.SpawnChainTransitionSystem/TransitionDatas& transitionDatas)

		Unity.Entities.Entity entity = .Instantiate(prefabEntity) //(Entity e)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		System.Single single = translation.z

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local14 = 0

		..ctor()
		System.Single single2 = translation.z

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		  = single2.
		  = single2.

		ProjectM.SpawnChainTransitionSystem.AttachEssentialSpawnChainInstanceComponents()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	static System.Void AttachEssentialSpawnChainInstanceComponents(Unity.Entities.Entity spawnChain, System.Int32 spawnChainElementIndex, Unity.Entities.Entity newInstance, Unity.Entities.Entity spawnedPrefab, EntityCommandBufferSafe spawnCommandBuffer, System.Nullable`1<ProjectM.AutoChainTransitionConstants> autoChainElementConstants, System.Double forwardedAutoChainTransitionSurplus, ProjectM.SpawnChainTransitionSystem/TransitionDatas& transitionDatas)
		ulong local8 = 0
		  = local8.

		if (get_HasValue != 0)
		      = local8.
		      = local8.

		    ProjectM.AutoChainInstanceData autoChainInstanceData = ProjectM.SpawnChainUtility.CreateAutoChainData()

		    .SetComponent<ProjectM.AutoChainInstanceData>(spawnChain, autoChainInstanceData) //(Entity e, T component)
		endif
        

		System.Boolean boolean = .HasComponent(spawnedPrefab) //(Entity entity)

		if (boolean != False)
            goto INSN_1847E500E
        endif
		ulong local12 = 0

		INSN_1847E500E:
		ulong local13 = 0

		System.Boolean boolean2 = .HasComponent(spawnChain) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1847E5052
        endif

		T item = .Item

		INSN_1847E5052:

		T item2 = .Item
		  = .
		  = .

		if (1 != 0)
            goto INSN_1847E50BF
        endif

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainChild>()

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		INSN_1847E50BF:

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainChild>()

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GuaranteedStaticTransform>()

		..ctor(componentType3, componentType4, componentType5) //(ComponentType a, ComponentType b, ComponentType c)
		ulong local27 = 0

		.AssertEntitySpawnedWithinECB(newInstance) //(Entity entity)

		.AddComponent(newInstance, local27) //(Entity e, ComponentTypes componentTypes)

		.AssertEntitySpawnedWithinECB(newInstance) //(Entity entity)

		.SetComponent<ProjectM.AutoChainInstanceData>()
		ulong local30 = 0

		.AssertEntitySpawnedWithinECB(newInstance) //(Entity entity)

		.SetComponent<ProjectM.AutoChainInstanceData>(newInstance, local30) //(Entity e, T component)

		System.Boolean boolean3 = .HasComponent(spawnedPrefab) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1847E52A1
        endif

		[instruction error - managed method being called is null]
		  = boolean3.

		.AssertEntitySpawnedWithinECB(newInstance) //(Entity entity)

		.SetComponent<ProjectM.AutoChainInstanceData>()

		INSN_1847E52A1:

		.SetComponent<ProjectM.SpawnChainData/ActiveChildElement>()

		Unity.Entities.Entity entity = .CreateEntity()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainTransitionEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>EnqueueTransitionEvents_entityQuery = constant26
		this._EventQuery = constant27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("EnqueueTransitionEvents", {'constant37' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>EnqueueTransitionEvents_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForEnqueueTransitionEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainTransitionEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem
	static System.Void Initialize$<>c__DisplayClass_EnqueueTransitionEvents_RunWithoutJobSystem_000018AA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


