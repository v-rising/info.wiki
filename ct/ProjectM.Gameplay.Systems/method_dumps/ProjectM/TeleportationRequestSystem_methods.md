Type: TeleportationRequestSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrierSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.Terrain.ChunkObjectManager existingSystem4 = world4.GetExistingSystem<ProjectM.Terrain.ChunkObjectManager>()
		this._ChunkPortalManager = existingSystem4
		Unity.Entities.EntityQuery _TeleportRequestQuery = this._TeleportRequestQuery

		base.RequireForUpdate(_TeleportRequestQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0x4A0
		ulong local6 = 0
		System.Int32 88 = 88
		ulong local7 = 0
		System.Int64 local8 = 808
		ProjectM.PrefabCollectionSystem local9 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local10 = local9._PrefabGuidToEntityMap
		ProjectM.Terrain.ChunkObjectManager local11 = this._ChunkPortalManager
		ulong local12 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> local13 = .GetChunkPortalsAsync()
		ulong local15 = 0

		.Complete()
		ProjectM.Terrain.ChunkObjectManager local16 = this._ChunkPortalManager
		ulong local17 = 0

		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> local18 = .GetNetherSpawnPositionsAsync()
		ulong local20 = 0

		.Complete()
		ProjectM.SpawnBarrier local21 = this._SpawnBarrierSystem
		ulong local22 = 0

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier local24 = this._DestroyBarrier
		ulong local25 = 0

		[instruction error - managed method being called is null]
		ulong local27 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local28 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local29 = 2
		System.Int32 local30 = local28.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	static Unity.Collections.NativeList`1<ProjectM.TeleportationRequestSystem/TeleportTarget> GetTargetAndFollowers(Unity.Entities.Entity target, Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> getFollowers, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead, Unity.Collections.Allocator allocator)

		..ctor()

		System.Boolean boolean = getDead.HasComponent()

		if (boolean != False)
		    ulong local7 = 0

		    ProjectM.Dead item = getDead.Item

		    getDead.Add()

		    System.Boolean boolean2 = getTranslation.HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<Unity.Transforms.Translation> item2 = getTranslation.Item

		        System.Int32 length = getTranslation.Length

		        if (length > 0)

		            Unity.Transforms.Translation item3 = getTranslation.Item
		              = item3.

		            System.Boolean boolean3 = getTranslation.HasComponent()

		            if (boolean3 == False)

		                System.Boolean boolean4 = getDead.HasComponent()

		                if (boolean4 != False)

		                    ProjectM.Dead item4 = getDead.Item

		                    getDead.Add()
		                endif
                        
		                local7 += 1

		                System.Int32 length2 = getTranslation.Length
		            endif
                    
		        else

		            UnityEngine.Debug.LogError("Attempted to teleport entity that didn't have a translation!") //(Object message)
		        endif
                
		        target.Index = 
		        return target



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	static System.Void TeleportTargetsToPosition(Unity.Collections.NativeList`1<ProjectM.TeleportationRequestSystem/TeleportTarget> targets, Unity.Mathematics.float3 targetPosition, System.Nullable`1<System.Single> targetCameraRotation, Unity.Entities.Entity travelBuffPrefab, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> getTravelBuff, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TeleportBuff> getTeleportBuff, ProjectM.BuffUtility/GetBuffComponentsFuncs& getBuffComponentFuncs, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 length = targets.Length

		if (length > 0)

		    ProjectM.TeleportationRequestSystem/TeleportTarget item = targets.Item

		    ProjectM.TeleportationRequestSystem/TeleportTarget item2 = targets.Item
		    ulong local16 = 0
		    System.Int32 2 = 2

		    System.Boolean boolean = ProjectM.BuffUtility.TrySpawnBuff()

		    if (boolean != False)

		        System.Boolean boolean2 = targets.HasComponent(travelBuffPrefab) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.TeleportationRequestSystem/TeleportTarget item3 = targets.Item
		              = item3.
		              = item3.

		            targets.SetComponent<ProjectM.TravelBuff>()
		        endif
                

		        System.Boolean boolean3 = targets.HasComponent(travelBuffPrefab) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_1822A1C6B
                endif

		        ProjectM.TeleportationRequestSystem/TeleportTarget item4 = targets.Item
		        System.Int32 version = item4.Entity.Version
		        System.Single single = targetPosition.z

		        System.Single valueOrDefault = targets.GetValueOrDefault()

		        targets.SetComponent<ProjectM.TeleportBuff>()

		        INSN_1822A1C6B:

		        ProjectM.TeleportationRequestSystem/TeleportTarget item5 = targets.Item

		        targets.SetComponent<Unity.Transforms.Translation>()
		    endif
            
		    local10 += 1

		    System.Int32 length2 = targets.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportationRequest>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>HandleTeleportationRequest_entityQuery = constant26
		this._TeleportRequestQuery = constant27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleTeleportationRequest", {'constant37' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleTeleportationRequest_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleTeleportationRequest_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportationRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem
	static System.Void Initialize$<>c__DisplayClass_HandleTeleportationRequest_RunWithoutJobSystem_00000E66$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


