Type: UpdateWeakRefsForNewEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.ReceivePacketSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.ReceivePacketSystem>()
		this._ReceivePacketSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = orCreateSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.Network.ReceivePacketSystem _ReceivePacketSystem = this._ReceivePacketSystem

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.NetSnapshot> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.NetSnapshot>()
		ulong local18 = 0
		  = bufferFromEntity.

		this.SetupJob(local18) //(JobParams& jobParams)

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem/WeakRefUpdateJob>()

		base.set_Dependency()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem2 = this._NetworkIdSystem

		Unity.Jobs.JobHandle dependency3 = .Dependency

		_NetworkIdSystem2.AddDependency()
		ProjectM.Network.ReceivePacketSystem _ReceivePacketSystem2 = this._ReceivePacketSystem

		Unity.Jobs.JobHandle dependency4 = .Dependency

		_ReceivePacketSystem2.AddDependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem
	System.Void SetupJob(ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem/WeakRefUpdateJob/JobParams& jobParams)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleAreaConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleAreaConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		jobParams.GetCastleAreaConnection = constant72
		jobParams. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		jobParams.GetCastleHeartConnection = constant74
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		jobParams.GetCastleHeartConnection.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.EditableTileModel>()
		jobParams.GetEditableTileModel = constant76
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		jobParams.GetEditableTileModel.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrisonCell> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrisonCell>()
		jobParams.GetPrisonCell = constant78
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		jobParams.GetPrisonCell.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()
		jobParams.GetTeam = constant80
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		jobParams.GetTeam.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetworkedSpawnChainChild> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.NetworkedSpawnChainChild>()
		jobParams.GetNetworkedSpawnChainChild = constant82
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		jobParams.GetNetworkedSpawnChainChild.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.EntityCreator>()
		jobParams.GetEntityCreator = constant84
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		jobParams.GetEntityCreator.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		jobParams.GetAbilityBar_Shared = constant86
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		jobParams.GetAbilityBar_Shared.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.AggroConsumer>()
		jobParams.GetAggroConsumer = constant88
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		jobParams.GetAggroConsumer.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoofOrnaments> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoofOrnaments>()
		jobParams.GetCastleRoofOrnaments = constant90
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		jobParams.GetCastleRoofOrnaments.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Sequencer.SpawnSequenceForEntity> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.Sequencer.SpawnSequenceForEntity>()
		jobParams.GetSpawnSequenceForEntity = constant92
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		jobParams.GetSpawnSequenceForEntity.m_Cache = m_Cache11

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityOwner> componentDataFromEntity12 = .GetComponentDataFromEntity<ProjectM.AbilityOwner>()
		jobParams.GetAbilityOwner = constant94
		Unity.Entities.LookupCache m_Cache12 = componentDataFromEntity12.m_Cache
		jobParams.GetAbilityOwner.m_Cache = m_Cache12

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam> componentDataFromEntity13 = .GetComponentDataFromEntity<ProjectM.UserTeam>()
		jobParams.GetUserTeam = constant96
		Unity.Entities.LookupCache m_Cache13 = componentDataFromEntity13.m_Cache
		jobParams.GetUserTeam.m_Cache = m_Cache13

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity14 = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		jobParams.GetAbilityTarget = constant98
		Unity.Entities.LookupCache m_Cache14 = componentDataFromEntity14.m_Cache
		jobParams.GetAbilityTarget.m_Cache = m_Cache14

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapIconTargetEntity> componentDataFromEntity15 = .GetComponentDataFromEntity<ProjectM.MapIconTargetEntity>()
		jobParams.GetMapIconTargetEntity = constant100
		Unity.Entities.LookupCache m_Cache15 = componentDataFromEntity15.m_Cache
		jobParams.GetMapIconTargetEntity.m_Cache = m_Cache15

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelToTarget> componentDataFromEntity16 = .GetComponentDataFromEntity<ProjectM.TravelToTarget>()
		jobParams.GetTravelToTarget = constant102
		Unity.Entities.LookupCache m_Cache16 = componentDataFromEntity16.m_Cache
		jobParams.GetTravelToTarget.m_Cache = m_Cache16

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupState> componentDataFromEntity17 = .GetComponentDataFromEntity<ProjectM.AbilityGroupState>()
		jobParams.GetAbilityGroupState = constant104
		Unity.Entities.LookupCache m_Cache17 = componentDataFromEntity17.m_Cache
		jobParams.GetAbilityGroupState.m_Cache = m_Cache17

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AchievementOwner> componentDataFromEntity18 = .GetComponentDataFromEntity<ProjectM.AchievementOwner>()
		jobParams.GetAchievementOwner = constant106
		Unity.Entities.LookupCache m_Cache18 = componentDataFromEntity18.m_Cache
		jobParams.GetAchievementOwner.m_Cache = m_Cache18

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity19 = .GetComponentDataFromEntity<ProjectM.Controller>()
		jobParams.GetController = constant108
		Unity.Entities.LookupCache m_Cache19 = componentDataFromEntity19.m_Cache
		jobParams.GetController.m_Cache = m_Cache19

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandDataProxy> componentDataFromEntity20 = .GetComponentDataFromEntity<ProjectM.Network.InputCommandDataProxy>()
		jobParams.GetInputCommandDataProxy = constant110
		Unity.Entities.LookupCache m_Cache20 = componentDataFromEntity20.m_Cache
		jobParams.GetInputCommandDataProxy.m_Cache = m_Cache20

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper> componentDataFromEntity21 = .GetComponentDataFromEntity<ProjectM.ProgressionMapper>()
		jobParams.GetProgressionMapper = constant112
		Unity.Entities.LookupCache m_Cache21 = componentDataFromEntity21.m_Cache
		jobParams.GetProgressionMapper.m_Cache = m_Cache21

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity22 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		jobParams.GetUser = constant114
		Unity.Entities.LookupCache m_Cache22 = componentDataFromEntity22.m_Cache
		jobParams.GetUser.m_Cache = m_Cache22

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equippable> componentDataFromEntity23 = .GetComponentDataFromEntity<ProjectM.Equippable>()
		jobParams.GetEquippable = constant116
		Unity.Entities.LookupCache m_Cache23 = componentDataFromEntity23.m_Cache
		jobParams.GetEquippable.m_Cache = m_Cache23

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> componentDataFromEntity24 = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		jobParams.GetAbilityGroupSlot = constant118
		Unity.Entities.LookupCache m_Cache24 = componentDataFromEntity24.m_Cache
		jobParams.GetAbilityGroupSlot.m_Cache = m_Cache24

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity25 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		jobParams.GetAbilityState = constant120
		Unity.Entities.LookupCache m_Cache25 = componentDataFromEntity25.m_Cache
		jobParams.GetAbilityState.m_Cache = m_Cache25

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RespawnPoint> componentDataFromEntity26 = .GetComponentDataFromEntity<ProjectM.RespawnPoint>()
		jobParams.GetRespawnPoint = constant122
		Unity.Entities.LookupCache m_Cache26 = componentDataFromEntity26.m_Cache
		jobParams.GetRespawnPoint.m_Cache = m_Cache26

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleIsland> componentDataFromEntity27 = .GetComponentDataFromEntity<ProjectM.CastleIsland>()
		jobParams.GetCastleIsland = constant124
		Unity.Entities.LookupCache m_Cache27 = componentDataFromEntity27.m_Cache
		jobParams.GetCastleIsland.m_Cache = m_Cache27

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Salvagestation> componentDataFromEntity28 = .GetComponentDataFromEntity<ProjectM.Salvagestation>()
		jobParams.GetSalvagestation = constant126
		Unity.Entities.LookupCache m_Cache28 = componentDataFromEntity28.m_Cache
		jobParams.GetSalvagestation.m_Cache = m_Cache28

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlaceTilemodelAbility> componentDataFromEntity29 = .GetComponentDataFromEntity<ProjectM.PlaceTilemodelAbility>()
		jobParams.GetPlaceTilemodelAbility = constant128
		Unity.Entities.LookupCache m_Cache29 = componentDataFromEntity29.m_Cache
		jobParams.GetPlaceTilemodelAbility.m_Cache = m_Cache29

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorRoof> componentDataFromEntity30 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloorRoof>()
		jobParams.GetCastleFloorRoof = constant130
		Unity.Entities.LookupCache m_Cache30 = componentDataFromEntity30.m_Cache
		jobParams.GetCastleFloorRoof.m_Cache = m_Cache30

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity31 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		jobParams.GetCastleRoomConnection = constant132
		Unity.Entities.LookupCache m_Cache31 = componentDataFromEntity31.m_Cache
		jobParams.GetCastleRoomConnection.m_Cache = m_Cache31

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> componentDataFromEntity32 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		jobParams.GetUserOwner = constant134
		Unity.Entities.LookupCache m_Cache32 = componentDataFromEntity32.m_Cache
		jobParams.GetUserOwner.m_Cache = m_Cache32

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FeedableInventory> componentDataFromEntity33 = .GetComponentDataFromEntity<ProjectM.FeedableInventory>()
		jobParams.GetFeedableInventory = constant136
		Unity.Entities.LookupCache m_Cache33 = componentDataFromEntity33.m_Cache
		jobParams.GetFeedableInventory.m_Cache = m_Cache33

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> componentDataFromEntity34 = .GetComponentDataFromEntity<ProjectM.InventoryOwner>()
		jobParams.GetInventoryOwner = constant138
		Unity.Entities.LookupCache m_Cache34 = componentDataFromEntity34.m_Cache
		jobParams.GetInventoryOwner.m_Cache = m_Cache34

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantConnectedCoffin> componentDataFromEntity35 = .GetComponentDataFromEntity<ProjectM.ServantConnectedCoffin>()
		jobParams.GetServantConnectedCoffin = constant140
		Unity.Entities.LookupCache m_Cache35 = componentDataFromEntity35.m_Cache
		jobParams.GetServantConnectedCoffin.m_Cache = m_Cache35

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantEquipment> componentDataFromEntity36 = .GetComponentDataFromEntity<ProjectM.ServantEquipment>()
		jobParams.GetServantEquipment = constant142
		Unity.Entities.LookupCache m_Cache36 = componentDataFromEntity36.m_Cache
		jobParams.GetServantEquipment.m_Cache = m_Cache36

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanInviteRequest> componentDataFromEntity37 = .GetComponentDataFromEntity<ProjectM.ClanInviteRequest>()
		jobParams.GetClanInviteRequest = constant144
		Unity.Entities.LookupCache m_Cache37 = componentDataFromEntity37.m_Cache
		jobParams.GetClanInviteRequest.m_Cache = m_Cache37

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Refinementstation> componentDataFromEntity38 = .GetComponentDataFromEntity<ProjectM.Refinementstation>()
		jobParams.GetRefinementstation = constant146
		Unity.Entities.LookupCache m_Cache38 = componentDataFromEntity38.m_Cache
		jobParams.GetRefinementstation.m_Cache = m_Cache38

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ScrollingCombatTextMessage> componentDataFromEntity39 = .GetComponentDataFromEntity<ProjectM.ScrollingCombatTextMessage>()
		jobParams.GetScrollingCombatTextMessage = constant148
		Unity.Entities.LookupCache m_Cache39 = componentDataFromEntity39.m_Cache
		jobParams.GetScrollingCombatTextMessage.m_Cache = m_Cache39

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> componentDataFromEntity40 = .GetComponentDataFromEntity<ProjectM.Equipment>()
		jobParams.GetEquipment = constant150
		Unity.Entities.LookupCache m_Cache40 = componentDataFromEntity40.m_Cache
		jobParams.GetEquipment.m_Cache = m_Cache40

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity41 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		jobParams.GetPlayerCharacter = constant152
		Unity.Entities.LookupCache m_Cache41 = componentDataFromEntity41.m_Cache
		jobParams.GetPlayerCharacter.m_Cache = m_Cache41

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> componentDataFromEntity42 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		jobParams.GetServantCoffinstation = constant154
		Unity.Entities.LookupCache m_Cache42 = componentDataFromEntity42.m_Cache
		jobParams.GetServantCoffinstation.m_Cache = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		jobParams.GetCastleBuildingAttachedChildrenBuffer = constant156
		  = bufferFromEntity.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		jobParams.GetCastleBuildingAttachToParentsBuffer = constant158
		  = bufferFromEntity2.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.InventoryBuffer>()
		jobParams.GetInventoryBuffer = constant160
		  = bufferFromEntity3.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		jobParams.GetAbilityGroupSlotBuffer = constant162
		  = bufferFromEntity4.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.TeamAllies>()
		jobParams.GetTeamAllies = constant164
		  = bufferFromEntity5.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnedUnitsBuffer> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.SpawnedUnitsBuffer>()
		jobParams.GetSpawnedUnitsBuffer = constant166
		  = bufferFromEntity6.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.AbilityStateBuffer>()
		jobParams.GetAbilityStateBuffer = constant168
		  = bufferFromEntity7.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.AllyPermission> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.AllyPermission>()
		jobParams.GetAllyPermission = constant170
		  = bufferFromEntity8.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.RespawnPointOwnerBuffer> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.RespawnPointOwnerBuffer>()
		jobParams.GetRespawnPointOwnerBuffer = constant172
		  = bufferFromEntity9.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.UnlockedWaypointElement>()
		jobParams.GetUnlockedWaypointElement = constant174
		  = bufferFromEntity10.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.UserMapZoneElement> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.UserMapZoneElement>()
		jobParams.GetUserMapZoneElement = constant176
		  = bufferFromEntity11.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.ActiveServantMission> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.ActiveServantMission>()
		jobParams.GetActiveServantMission = constant178
		  = bufferFromEntity12.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> bufferFromEntity13 = .GetBufferFromEntity<ProjectM.FollowerBuffer>()
		jobParams.GetFollowerBuffer = constant180
		  = bufferFromEntity13.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferFromEntity14 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		jobParams.GetSnapshot_AbilityGroupSlotBuffer = constant182
		  = bufferFromEntity14.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityStateBuffer> bufferFromEntity15 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		jobParams.GetSnapshot_AbilityStateBuffer = constant184
		  = bufferFromEntity15.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActiveServantMission> bufferFromEntity16 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActiveServantMission>()
		jobParams.GetSnapshot_ActiveServantMission = constant186
		  = bufferFromEntity16.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AllyPermission> bufferFromEntity17 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AllyPermission>()
		jobParams.GetSnapshot_AllyPermission = constant188
		  = bufferFromEntity17.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferFromEntity18 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		jobParams.GetSnapshot_CastleBuildingAttachedChildrenBuffer = constant190
		  = bufferFromEntity18.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferFromEntity19 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		jobParams.GetSnapshot_CastleBuildingAttachToParentsBuffer = constant192
		  = bufferFromEntity19.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_FollowerBuffer> bufferFromEntity20 = .GetBufferFromEntity<ProjectM.Network.Snapshot_FollowerBuffer>()
		jobParams.GetSnapshot_FollowerBuffer = constant194
		  = bufferFromEntity20.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferFromEntity21 = .GetBufferFromEntity<ProjectM.Network.Snapshot_InventoryBuffer>()
		jobParams.GetSnapshot_InventoryBuffer = constant196
		  = bufferFromEntity21.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> bufferFromEntity22 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		jobParams.GetSnapshot_RespawnPointOwnerBuffer = constant198
		  = bufferFromEntity22.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferFromEntity23 = .GetBufferFromEntity<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		jobParams.GetSnapshot_SpawnedUnitsBuffer = constant200
		  = bufferFromEntity23.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_TeamAllies> bufferFromEntity24 = .GetBufferFromEntity<ProjectM.Network.Snapshot_TeamAllies>()
		jobParams.GetSnapshot_TeamAllies = constant202
		  = bufferFromEntity24.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> bufferFromEntity25 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		jobParams.GetSnapshot_UnlockedWaypointElement = constant204
		  = bufferFromEntity25.
		jobParams. = m_Cache42

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UserMapZoneElement> bufferFromEntity26 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UserMapZoneElement>()
		jobParams.GetSnapshot_UserMapZoneElement = constant207
		  = bufferFromEntity26.
		jobParams. = m_Cache42
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


