Type: MakePacketSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._ConnectedUserQuery = constant15

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkProfilerSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkProfilerSystem>()
		this._NetworkProfiler = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.PrioritizeSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Network.PrioritizeSystem>()
		this._PrioritizeSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void OnUpdate()
		System.Int32 80 = 80
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.Network.PrioritizeSystem _PrioritizeSystem = this._PrioritizeSystem

		Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization> attachParentPrioritizationAsync = .GetAttachParentPrioritizationAsync()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ConnectedUser> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.ConnectedUser>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Network.User>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserNetBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.UserNetBuffer>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserEntityNetworkState> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.UserEntityNetworkState>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserDestroyedEntityBuffer> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Network.UserDestroyedEntityBuffer>()

		Unity.Entities.World world = base.World

		ProjectM.Network.PacketBookkeeperSystem existingSystem = world.GetExistingSystem<ProjectM.Network.PacketBookkeeperSystem>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.DestroyedEntity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.DestroyedEntity>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.FrameChanged> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.FrameChanged>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedTimeout> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedTimeout>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkSnapshot> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Network.NetworkSnapshot>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedSettings> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedSettings>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.NetSnapshot> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.NetSnapshot>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.SnapshotFrameChangedBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Network.SnapshotFrameChangedBuffer>()
		  = bufferFromEntity4.

		Unity.Core.TimeData time = base.Time

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 80 = 80
		ulong local66 = 0

		this.SetupJob(local66) //(JobParams& job)
		Unity.Entities.EntityQuery _ConnectedUserQuery = this._ConnectedUserQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobEntityBatchExtensions.ScheduleParallel<ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob>()

		base.set_Dependency()
		ProjectM.Network.NetworkProfilerSystem _NetworkProfiler = this._NetworkProfiler

		Unity.Jobs.JobHandle dependency4 = .Dependency
		ProjectM.Network.PrioritizeSystem _PrioritizeSystem2 = this._PrioritizeSystem

		Unity.Jobs.JobHandle dependency5 = .Dependency

		_PrioritizeSystem2.AddDependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void SetupJob(ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob/JobParams& job)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityChargeCooldowns> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityChargeCooldowns>()
		  = bufferFromEntity.
		job.GetSnapshot_AbilityChargeCooldowns = constant37
		job. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		job.GetSnapshot_AbilityGroupSlotBuffer = constant40
		  = bufferFromEntity2.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityStateBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		job.GetSnapshot_AbilityStateBuffer = constant43
		  = bufferFromEntity3.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AchievementInProgressElement> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AchievementInProgressElement>()
		job.GetSnapshot_AchievementInProgressElement = constant46
		  = bufferFromEntity4.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActionBarSlotElement> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActionBarSlotElement>()
		job.GetSnapshot_ActionBarSlotElement = constant49
		  = bufferFromEntity5.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActiveServantMission> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActiveServantMission>()
		job.GetSnapshot_ActiveServantMission = constant52
		  = bufferFromEntity6.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AllyPermission> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AllyPermission>()
		job.GetSnapshot_AllyPermission = constant55
		  = bufferFromEntity7.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_BloodHuntBuffer> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.Network.Snapshot_BloodHuntBuffer>()
		job.GetSnapshot_BloodHuntBuffer = constant58
		  = bufferFromEntity8.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		job.GetSnapshot_CastleBuildingAttachedChildrenBuffer = constant61
		  = bufferFromEntity9.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		job.GetSnapshot_CastleBuildingAttachToParentsBuffer = constant64
		  = bufferFromEntity10.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_FollowerBuffer> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.Network.Snapshot_FollowerBuffer>()
		job.GetSnapshot_FollowerBuffer = constant67
		  = bufferFromEntity11.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.Network.Snapshot_InventoryBuffer>()
		job.GetSnapshot_InventoryBuffer = constant70
		  = bufferFromEntity12.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PerksBuffer> bufferFromEntity13 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PerksBuffer>()
		job.GetSnapshot_PerksBuffer = constant73
		  = bufferFromEntity13.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement> bufferFromEntity14 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>()
		job.GetSnapshot_ProgressionBookBlueprintElement = constant76
		  = bufferFromEntity14.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement> bufferFromEntity15 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>()
		job.GetSnapshot_ProgressionBookRecipeElement = constant78
		  = bufferFromEntity15.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement> bufferFromEntity16 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>()
		job.GetSnapshot_ProgressionBookShapeshiftElement = constant82
		  = bufferFromEntity16.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookTechElement> bufferFromEntity17 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookTechElement>()
		job.GetSnapshot_ProgressionBookTechElement = constant85
		  = bufferFromEntity17.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer> bufferFromEntity18 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer>()
		job.GetSnapshot_PylonstationCastleClaimBuffer = constant88
		  = bufferFromEntity18.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer> bufferFromEntity19 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer>()
		job.GetSnapshot_PylonstationCastleDestroyBuffer = constant91
		  = bufferFromEntity19.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer> bufferFromEntity20 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer>()
		job.GetSnapshot_PylonstationUpgradesBuffer = constant94
		  = bufferFromEntity20.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> bufferFromEntity21 = .GetBufferFromEntity<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		job.GetSnapshot_QueuedWorkstationCraftAction = constant97
		  = bufferFromEntity21.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> bufferFromEntity22 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		job.GetSnapshot_RefinementstationRecipesBuffer = constant99
		  = bufferFromEntity22.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ResearchBuffer> bufferFromEntity23 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ResearchBuffer>()
		job.GetSnapshot_ResearchBuffer = constant103
		  = bufferFromEntity23.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> bufferFromEntity24 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		job.GetSnapshot_RespawnPointOwnerBuffer = constant106
		  = bufferFromEntity24.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer> bufferFromEntity25 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>()
		job.GetSnapshot_Restricted_InventoryBuffer = constant109
		  = bufferFromEntity25.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry> bufferFromEntity26 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>()
		job.GetSnapshot_Script_BloodKey_SenseCastle_Entry = constant112
		  = bufferFromEntity26.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferFromEntity27 = .GetBufferFromEntity<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		job.GetSnapshot_SpawnedUnitsBuffer = constant115
		  = bufferFromEntity27.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_TeamAllies> bufferFromEntity28 = .GetBufferFromEntity<ProjectM.Network.Snapshot_TeamAllies>()
		job.GetSnapshot_TeamAllies = constant118
		  = bufferFromEntity28.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> bufferFromEntity29 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		job.GetSnapshot_UnlockedWaypointElement = constant121
		  = bufferFromEntity29.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedVBlood> bufferFromEntity30 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedVBlood>()
		job.GetSnapshot_UnlockedVBlood = constant123
		  = bufferFromEntity30.
		job. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UserMapZoneElement> bufferFromEntity31 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UserMapZoneElement>()
		job.GetSnapshot_UserMapZoneElement = constant127
		  = bufferFromEntity31.
		job. = constant37
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


