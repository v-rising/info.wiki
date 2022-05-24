Type: SetSnapshotOnDestroyedEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NewDestroyedEntity>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DestroyedEntity>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkSnapshot>()
		local1[2] = componentType3

		[instruction error - managed method being called is null]
		this._DestroyQuery = constant18

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem
		Unity.Entities.EntityQuery _DestroyQuery = this._DestroyQuery

		base.RequireForUpdate(_DestroyQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem
	System.Void OnUpdate()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local2 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.DestroyedEntity> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.DestroyedEntity>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkSnapshot> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Network.NetworkSnapshot>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.NetSnapshot> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.NetSnapshot>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.SnapshotFrameChangedBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.SnapshotFrameChangedBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedSettings> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkedSettings>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.FrameChanged> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.FrameChanged>()
		ulong local24 = 0

		this.SetupJob(local24) //(JobParams& jobParams)
		Unity.Entities.EntityQuery _DestroyQuery = this._DestroyQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob>()

		base.set_Dependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem
	System.Void SetupJob(ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob/JobParams& jobParams)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityChargeCooldowns> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityChargeCooldowns>()
		  = bufferFromEntity.
		jobParams.GetSnapshot_AbilityChargeCooldowns = constant35
		jobParams. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		jobParams.GetSnapshot_AbilityGroupSlotBuffer = constant37
		  = bufferFromEntity2.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityStateBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		jobParams.GetSnapshot_AbilityStateBuffer = constant39
		  = bufferFromEntity3.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AchievementInProgressElement> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AchievementInProgressElement>()
		jobParams.GetSnapshot_AchievementInProgressElement = constant41
		  = bufferFromEntity4.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActionBarSlotElement> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActionBarSlotElement>()
		jobParams.GetSnapshot_ActionBarSlotElement = constant43
		  = bufferFromEntity5.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActiveServantMission> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActiveServantMission>()
		jobParams.GetSnapshot_ActiveServantMission = constant45
		  = bufferFromEntity6.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AllyPermission> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AllyPermission>()
		jobParams.GetSnapshot_AllyPermission = constant47
		  = bufferFromEntity7.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_BloodHuntBuffer> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.Network.Snapshot_BloodHuntBuffer>()
		jobParams.GetSnapshot_BloodHuntBuffer = constant49
		  = bufferFromEntity8.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		jobParams.GetSnapshot_CastleBuildingAttachedChildrenBuffer = constant51
		  = bufferFromEntity9.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		jobParams.GetSnapshot_CastleBuildingAttachToParentsBuffer = constant53
		  = bufferFromEntity10.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_FollowerBuffer> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.Network.Snapshot_FollowerBuffer>()
		jobParams.GetSnapshot_FollowerBuffer = constant55
		  = bufferFromEntity11.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.Network.Snapshot_InventoryBuffer>()
		jobParams.GetSnapshot_InventoryBuffer = constant57
		  = bufferFromEntity12.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PerksBuffer> bufferFromEntity13 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PerksBuffer>()
		jobParams.GetSnapshot_PerksBuffer = constant59
		  = bufferFromEntity13.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement> bufferFromEntity14 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>()
		jobParams.GetSnapshot_ProgressionBookBlueprintElement = constant61
		  = bufferFromEntity14.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement> bufferFromEntity15 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>()
		jobParams.GetSnapshot_ProgressionBookRecipeElement = constant63
		  = bufferFromEntity15.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement> bufferFromEntity16 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>()
		jobParams.GetSnapshot_ProgressionBookShapeshiftElement = constant65
		  = bufferFromEntity16.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookTechElement> bufferFromEntity17 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookTechElement>()
		jobParams.GetSnapshot_ProgressionBookTechElement = constant67
		  = bufferFromEntity17.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer> bufferFromEntity18 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer>()
		jobParams.GetSnapshot_PylonstationCastleClaimBuffer = constant69
		  = bufferFromEntity18.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer> bufferFromEntity19 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer>()
		jobParams.GetSnapshot_PylonstationCastleDestroyBuffer = constant71
		  = bufferFromEntity19.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer> bufferFromEntity20 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer>()
		jobParams.GetSnapshot_PylonstationUpgradesBuffer = constant73
		  = bufferFromEntity20.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> bufferFromEntity21 = .GetBufferFromEntity<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		jobParams.GetSnapshot_QueuedWorkstationCraftAction = constant75
		  = bufferFromEntity21.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> bufferFromEntity22 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		jobParams.GetSnapshot_RefinementstationRecipesBuffer = constant77
		  = bufferFromEntity22.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ResearchBuffer> bufferFromEntity23 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ResearchBuffer>()
		jobParams.GetSnapshot_ResearchBuffer = constant79
		  = bufferFromEntity23.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> bufferFromEntity24 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		jobParams.GetSnapshot_RespawnPointOwnerBuffer = constant81
		  = bufferFromEntity24.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer> bufferFromEntity25 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>()
		jobParams.GetSnapshot_Restricted_InventoryBuffer = constant83
		  = bufferFromEntity25.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry> bufferFromEntity26 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>()
		jobParams.GetSnapshot_Script_BloodKey_SenseCastle_Entry = constant85
		  = bufferFromEntity26.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferFromEntity27 = .GetBufferFromEntity<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		jobParams.GetSnapshot_SpawnedUnitsBuffer = constant87
		  = bufferFromEntity27.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_TeamAllies> bufferFromEntity28 = .GetBufferFromEntity<ProjectM.Network.Snapshot_TeamAllies>()
		jobParams.GetSnapshot_TeamAllies = constant89
		  = bufferFromEntity28.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> bufferFromEntity29 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		jobParams.GetSnapshot_UnlockedWaypointElement = constant91
		  = bufferFromEntity29.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedVBlood> bufferFromEntity30 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedVBlood>()
		jobParams.GetSnapshot_UnlockedVBlood = constant93
		  = bufferFromEntity30.
		jobParams. = constant35

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UserMapZoneElement> bufferFromEntity31 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UserMapZoneElement>()
		jobParams.GetSnapshot_UserMapZoneElement = constant96
		  = bufferFromEntity31.
		jobParams. = constant35
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


