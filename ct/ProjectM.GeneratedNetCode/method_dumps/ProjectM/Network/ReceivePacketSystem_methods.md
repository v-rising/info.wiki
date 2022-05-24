Type: ReceivePacketSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	ProjectM.Network.WeakRefTracker GetWeakRefTracker()
		this. = 
		this.m_StatePtr = 
		this._PrefabCollectionSystem = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkId> GetNetworkIndexToNetworkId()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	static ProjectM.Network.ReceivePacketSystem/EntityHeader ReadEntityHeader(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local1 = 0

		System.Boolean boolean = il2cppMethodInfo.ReadBoolean()

		System.Boolean boolean2 = il2cppMethodInfo.ReadBoolean()

		System.Boolean boolean3 = il2cppMethodInfo.ReadBoolean()

		System.Boolean boolean4 = il2cppMethodInfo.ReadBoolean()

		if (boolean == False)

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId()
		else

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId()

		    [instruction error - managed method being called is null]
		endif
        

		if (boolean != False)
            goto INSN_183695187
        endif

		INSN_183695187:
		ulong local16 = 0

		System.Int32 int32 = il2cppMethodInfo.ReadRangedInteger(local16, 0x1F40) //(Int32 min, Int32 max)
		netBuffer.m_data = networkId2
		netBuffer.m_bitLength = boolean
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void ResetDependency()

		.Complete()
		ulong local2 = 0
		this._Dependency = local2
		this._Dependency = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void AddDependency(Unity.Jobs.JobHandle dependency)
		Unity.Jobs.JobHandle _Dependency = this._Dependency

		[instruction error - managed method being called is null]
		this._Dependency = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ReceivedPacket>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacketBuffer>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._CreateEntitiesQuery = constant24
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		local5[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacketBuffer>()
		local5[1] = componentType4

		[instruction error - managed method being called is null]
		ulong local9 = 0
		this._ReceivePacketQuery = constant34
		System.Int32 4 = 4

		..ctor(1000, 4) //(Int32 capacity, Allocator allocator)
		ulong local10 = 0
		this._NetworkIndexToNetworkId = local9
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local11 = 0
		this._EntitiesToSpawn = local10
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._EntitiesToDestroy = local11

		ProjectM.Network.WeakRefTracker weakRefTracker = ProjectM.Network.WeakRefTracker.CreatePersistent()
		this._WeakRefTracker = constant46
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = weakRefTracker.References_ToNetworkId_FromWeakRef
		this._WeakRefTracker.References_ToNetworkId_FromWeakRef = references_ToNetworkId_FromWeakRef
		Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry> newEntities = weakRefTracker.NewEntities
		this._WeakRefTracker.NewEntities = newEntities

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.CopySnapshotsToEntitiesSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.Network.CopySnapshotsToEntitiesSystem>()
		this._CopySnapshotsToEntitiesSystem = orCreateSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		Unity.Entities.EntityQuery _CreateEntitiesQuery = this._CreateEntitiesQuery
		this._WorldFrame = constant59

		base.RequireForUpdate(_CreateEntitiesQuery) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.Network.ClientNetworkState>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void OnUpdate()
		ulong local1 = 0

		base.CompleteDependency()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 local13 = singleton.Frame
		System.Int32 local14 = singleton.Frame

		this.CreateEntities()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ReceivedPacket> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.ReceivedPacket>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.ReceivedPacketBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.ReceivedPacketBuffer>()

		Unity.Core.TimeData time = base.Time

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.NetSnapshot> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.NetSnapshot>()
		  = bufferFromEntity.

		this.SetupJob()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkSnapshot> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkSnapshot>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.ClientNetworkSnapshotState> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.ClientNetworkSnapshotState>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedTimeout> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedTimeout>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Networked> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.Networked>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		ProjectM.Network.CopySnapshotsToEntitiesSystem _CopySnapshotsToEntitiesSystem = this._CopySnapshotsToEntitiesSystem
		Unity.Entities.EntityQuery _ReceivePacketQuery = this._ReceivePacketQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.ReceivePacketSystem/ReceivePacketJob>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void CreateEntities(System.Int32 currentFrame, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkEntityMap)
		ulong local3 = 0
		ulong local6 = 0

		System.Single unscaledTime = UnityEngine.Time.unscaledTime

		.Clear()

		.Clear()
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ReceivedPacket> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.ReceivedPacket>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.ReceivedPacketBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.ReceivedPacketBuffer>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.ClientNetworkState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.ClientNetworkState>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.ReceivedServerFrame> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.ReceivedServerFrame>()
		  = bufferFromEntity.

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedTimeout> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedTimeout>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.DisabledDueToTimeout> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.DisabledDueToTimeout>()

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity2 = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.AttachedBuffer>()
		  = bufferFromEntity3.
		Unity.Entities.EntityQuery _CreateEntitiesQuery = this._CreateEntitiesQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.ReceivePacketSystem/CreateEntitiesJob>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]

		this.Dispose()

		this.SpawnNewEntities()

		this.DestroyEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void DestroyEntities(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkedIdToEntityMap)
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = networkedIdToEntityMap.TryGetValue()

		    if (boolean != False)
		        ulong local6 = 0

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = this.HasComponent<ProjectM.PrefabGUID>(local6) //(Entity entity)

		        if (boolean2 != False)
		            ulong local9 = 0

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.Shared.DestroyUtility.Destroy(entityManager2, local9, 22) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		        else
		            System.Object[] local12 = new System.Object[5]
		            local12[0] = local12
		            local12[1] = local12
		            local12[2] = local12
		            local12[3] = local12
		            local12[4] = local12

		            System.String string = System.String.Format("CreateEntitiesJob: NetworkedIdToEntityMap contained a destroyed entity. This shouldn't happen! Entity: {0}:{1} NetworkId: '{2},{3}' PrefabGuid: {4}.", local12) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local2 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void SetupJob(ProjectM.Network.ReceivePacketSystem/ReceivePacketJob/JobParams& receivePacketJob)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityChargeCooldowns> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityChargeCooldowns>()
		  = bufferFromEntity.
		receivePacketJob.GetSnapshot_AbilityChargeCooldowns = constant35
		receivePacketJob. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		receivePacketJob.GetSnapshot_AbilityGroupSlotBuffer = constant37
		  = bufferFromEntity2.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityStateBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		receivePacketJob.GetSnapshot_AbilityStateBuffer = constant39
		  = bufferFromEntity3.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AchievementInProgressElement> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AchievementInProgressElement>()
		receivePacketJob.GetSnapshot_AchievementInProgressElement = constant41
		  = bufferFromEntity4.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActionBarSlotElement> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActionBarSlotElement>()
		receivePacketJob.GetSnapshot_ActionBarSlotElement = constant43
		  = bufferFromEntity5.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActiveServantMission> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActiveServantMission>()
		receivePacketJob.GetSnapshot_ActiveServantMission = constant45
		  = bufferFromEntity6.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AllyPermission> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AllyPermission>()
		receivePacketJob.GetSnapshot_AllyPermission = constant47
		  = bufferFromEntity7.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_BloodHuntBuffer> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.Network.Snapshot_BloodHuntBuffer>()
		receivePacketJob.GetSnapshot_BloodHuntBuffer = constant49
		  = bufferFromEntity8.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		receivePacketJob.GetSnapshot_CastleBuildingAttachedChildrenBuffer = constant51
		  = bufferFromEntity9.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		receivePacketJob.GetSnapshot_CastleBuildingAttachToParentsBuffer = constant53
		  = bufferFromEntity10.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_FollowerBuffer> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.Network.Snapshot_FollowerBuffer>()
		receivePacketJob.GetSnapshot_FollowerBuffer = constant55
		  = bufferFromEntity11.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.Network.Snapshot_InventoryBuffer>()
		receivePacketJob.GetSnapshot_InventoryBuffer = constant57
		  = bufferFromEntity12.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PerksBuffer> bufferFromEntity13 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PerksBuffer>()
		receivePacketJob.GetSnapshot_PerksBuffer = constant59
		  = bufferFromEntity13.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement> bufferFromEntity14 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>()
		receivePacketJob.GetSnapshot_ProgressionBookBlueprintElement = constant61
		  = bufferFromEntity14.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement> bufferFromEntity15 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>()
		receivePacketJob.GetSnapshot_ProgressionBookRecipeElement = constant63
		  = bufferFromEntity15.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement> bufferFromEntity16 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>()
		receivePacketJob.GetSnapshot_ProgressionBookShapeshiftElement = constant65
		  = bufferFromEntity16.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookTechElement> bufferFromEntity17 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookTechElement>()
		receivePacketJob.GetSnapshot_ProgressionBookTechElement = constant67
		  = bufferFromEntity17.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer> bufferFromEntity18 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer>()
		receivePacketJob.GetSnapshot_PylonstationCastleClaimBuffer = constant69
		  = bufferFromEntity18.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer> bufferFromEntity19 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer>()
		receivePacketJob.GetSnapshot_PylonstationCastleDestroyBuffer = constant71
		  = bufferFromEntity19.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer> bufferFromEntity20 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer>()
		receivePacketJob.GetSnapshot_PylonstationUpgradesBuffer = constant73
		  = bufferFromEntity20.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> bufferFromEntity21 = .GetBufferFromEntity<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		receivePacketJob.GetSnapshot_QueuedWorkstationCraftAction = constant75
		  = bufferFromEntity21.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> bufferFromEntity22 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		receivePacketJob.GetSnapshot_RefinementstationRecipesBuffer = constant77
		  = bufferFromEntity22.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ResearchBuffer> bufferFromEntity23 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ResearchBuffer>()
		receivePacketJob.GetSnapshot_ResearchBuffer = constant79
		  = bufferFromEntity23.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> bufferFromEntity24 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		receivePacketJob.GetSnapshot_RespawnPointOwnerBuffer = constant81
		  = bufferFromEntity24.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer> bufferFromEntity25 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>()
		receivePacketJob.GetSnapshot_Restricted_InventoryBuffer = constant83
		  = bufferFromEntity25.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry> bufferFromEntity26 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>()
		receivePacketJob.GetSnapshot_Script_BloodKey_SenseCastle_Entry = constant85
		  = bufferFromEntity26.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferFromEntity27 = .GetBufferFromEntity<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		receivePacketJob.GetSnapshot_SpawnedUnitsBuffer = constant87
		  = bufferFromEntity27.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_TeamAllies> bufferFromEntity28 = .GetBufferFromEntity<ProjectM.Network.Snapshot_TeamAllies>()
		receivePacketJob.GetSnapshot_TeamAllies = constant89
		  = bufferFromEntity28.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> bufferFromEntity29 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		receivePacketJob.GetSnapshot_UnlockedWaypointElement = constant91
		  = bufferFromEntity29.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedVBlood> bufferFromEntity30 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedVBlood>()
		receivePacketJob.GetSnapshot_UnlockedVBlood = constant93
		  = bufferFromEntity30.
		receivePacketJob. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UserMapZoneElement> bufferFromEntity31 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UserMapZoneElement>()
		receivePacketJob.GetSnapshot_UserMapZoneElement = constant96
		  = bufferFromEntity31.
		receivePacketJob. = constant35
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void ConvertPrefabsOnDemand()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void SpawnNewEntities(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkEntityMap)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = .Length

		if (length != 0)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item = .Item

		        System.Boolean boolean = .TryGetValue()

		        if (boolean == False)
		            local13 = _EntitiesToSpawn

		            System.String string = System.String.Format("Can't find prefab with hash: {0}. This might cause deserialization exceptions.", local13) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        else

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            Unity.Entities.Entity entity = this.Instantiate(local3) //(Entity srcEntity)

		            System.Boolean boolean2 = base.HasComponent<ProjectM.Network.NetworkSnapshot>(entity) //(Entity entity)

		            if (boolean2 != False)

		                ProjectM.Network.NetworkSnapshot component = base.GetComponent<ProjectM.Network.NetworkSnapshot>(entity) //(Entity entity)

		                this.CreateEntity()

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                this.SetComponentData<ProjectM.Network.NetworkId>()

		                networkEntityMap.set_Item()

		                if (entityManager2 != 0)

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DisabledWaitingForSync' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		                    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		                    ulong local35 = 0

		                    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		                    .AddComponents()
		                endif
                        
		                local3 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClientNetworkState>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientNetworkState_5 = constant12
		return
		throw new System.NullReferenceException()


