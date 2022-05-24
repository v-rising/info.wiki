Type: StartValueSnapshotsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local2[0] = componentType
		System.Int32 1 = 1

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(1, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_181EDBD25
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._RegisterEventQuery = constant26

		base.RequireForUpdate()
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkSnapshotType>()
		local9[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local9[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local9[2] = componentType4

		[instruction error - managed method being called is null]
		ulong local14 = 0
		this._SnapshotQuery = constant40
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 capacity, Allocator allocator)
		ulong local15 = 0
		this._NetworkSnapshotTypes = local14

		local15..ctor()
		return
		throw new System.NullReferenceException()

		INSN_181EDBD25:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void SetupJob(ProjectM.Network.StartValueSnapshotsSystem/StartValueSnapshotsJob/JobParams& jobParams)

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleAreaConnection> componentTypeHandle = .GetComponentTypeHandle<ProjectM.CastleBuilding.CastleAreaConnection>()
		jobParams.CastleAreaConnectionType = constant213

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleHeartConnection> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.CastleBuilding.CastleHeartConnection>()
		jobParams.CastleHeartConnectionType = constant217

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleWorkstation> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.CastleWorkstation>()
		jobParams.CastleWorkstationType = constant221

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CreatedTime> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.CreatedTime>()
		jobParams.CreatedTimeType = constant225

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DismantleDestroyData> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.DismantleDestroyData>()
		jobParams.DismantleDestroyDataType = constant229

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EditableTileModel> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.EditableTileModel>()
		jobParams.EditableTileModelType = constant233

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Health> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.Health>()
		jobParams.HealthType = constant237

		Unity.Entities.ComponentTypeHandle`1<ProjectM.InteractedUpon> componentTypeHandle8 = .GetComponentTypeHandle<ProjectM.InteractedUpon>()
		jobParams.InteractedUponType = constant241

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PrisonCell> componentTypeHandle9 = .GetComponentTypeHandle<ProjectM.PrisonCell>()
		jobParams.PrisonCellType = constant245

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Prisonstation> componentTypeHandle10 = .GetComponentTypeHandle<ProjectM.Prisonstation>()
		jobParams.PrisonstationType = constant249

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticTransformCompatible> componentTypeHandle11 = .GetComponentTypeHandle<ProjectM.StaticTransformCompatible>()
		jobParams.StaticTransformCompatibleType = constant253

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StationServants> componentTypeHandle12 = .GetComponentTypeHandle<ProjectM.StationServants>()
		jobParams.StationServantsType = constant257

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Team> componentTypeHandle13 = .GetComponentTypeHandle<ProjectM.Team>()
		jobParams.TeamType = constant261

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Tiles.TileModel> componentTypeHandle14 = .GetComponentTypeHandle<ProjectM.Tiles.TileModel>()
		jobParams.TileModelType = constant265

		Unity.Entities.BufferTypeHandle`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		jobParams.CastleBuildingAttachedChildrenBufferType = constant268

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		jobParams.Snapshot_CastleBuildingAttachedChildrenBufferType = constant272

		Unity.Entities.BufferTypeHandle`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		jobParams.CastleBuildingAttachToParentsBufferType = constant275

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferTypeHandle4 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		jobParams.Snapshot_CastleBuildingAttachToParentsBufferType = constant279

		Unity.Entities.BufferTypeHandle`1<ProjectM.InventoryBuffer> bufferTypeHandle5 = .GetBufferTypeHandle<ProjectM.InventoryBuffer>()
		jobParams.InventoryBufferType = constant282

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferTypeHandle6 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_InventoryBuffer>()
		jobParams.Snapshot_InventoryBufferType = constant286

		Unity.Entities.BufferTypeHandle`1<ProjectM.QueuedWorkstationCraftAction> bufferTypeHandle7 = .GetBufferTypeHandle<ProjectM.QueuedWorkstationCraftAction>()
		jobParams.QueuedWorkstationCraftActionType = constant289

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> bufferTypeHandle8 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		jobParams.Snapshot_QueuedWorkstationCraftActionType = constant293

		Unity.Entities.ComponentTypeHandle`1<ProjectM.NetworkedSpawnChainChild> componentTypeHandle15 = .GetComponentTypeHandle<ProjectM.NetworkedSpawnChainChild>()
		jobParams.NetworkedSpawnChainChildType = constant295

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> componentTypeHandle16 = .GetComponentTypeHandle<ProjectM.Buff>()
		jobParams.BuffType = constant301

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityCreator> componentTypeHandle17 = .GetComponentTypeHandle<ProjectM.EntityCreator>()
		jobParams.EntityCreatorType = constant305

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityOwner> componentTypeHandle18 = .GetComponentTypeHandle<ProjectM.EntityOwner>()
		jobParams.EntityOwnerType = constant309

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared> componentTypeHandle19 = .GetComponentTypeHandle<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()
		jobParams.Script_GarlicAreaDebuff_DataSharedType = constant313

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityBar_Shared> componentTypeHandle20 = .GetComponentTypeHandle<ProjectM.AbilityBar_Shared>()
		jobParams.AbilityBar_SharedType = constant317

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroConsumer> componentTypeHandle21 = .GetComponentTypeHandle<ProjectM.AggroConsumer>()
		jobParams.AggroConsumerType = constant321

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AiMove_Shared> componentTypeHandle22 = .GetComponentTypeHandle<ProjectM.AiMove_Shared>()
		jobParams.AiMove_SharedType = constant325

		Unity.Entities.ComponentTypeHandle`1<ProjectM.BloodConsumeSource> componentTypeHandle23 = .GetComponentTypeHandle<ProjectM.BloodConsumeSource>()
		jobParams.BloodConsumeSourceType = constant329

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Hybrid.DeathRagdollForce> componentTypeHandle24 = .GetComponentTypeHandle<ProjectM.Hybrid.DeathRagdollForce>()
		jobParams.DeathRagdollForceType = constant333

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DynamicCollision> componentTypeHandle25 = .GetComponentTypeHandle<ProjectM.DynamicCollision>()
		jobParams.DynamicCollisionType = constant337

		Unity.Entities.ComponentTypeHandle`1<ProjectM.FactionReference> componentTypeHandle26 = .GetComponentTypeHandle<ProjectM.FactionReference>()
		jobParams.FactionReferenceType = constant341

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Height> componentTypeHandle27 = .GetComponentTypeHandle<ProjectM.Height>()
		jobParams.HeightType = constant343

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Hybrid.HybridModelSeed> componentTypeHandle28 = .GetComponentTypeHandle<ProjectM.Hybrid.HybridModelSeed>()
		jobParams.HybridModelSeedType = constant349

		Unity.Entities.ComponentTypeHandle`1<ProjectM.IsSpellControlled> componentTypeHandle29 = .GetComponentTypeHandle<ProjectM.IsSpellControlled>()
		jobParams.IsSpellControlledType = constant353

		Unity.Entities.ComponentTypeHandle`1<ProjectM.LifeTime> componentTypeHandle30 = .GetComponentTypeHandle<ProjectM.LifeTime>()
		jobParams.LifeTimeType = constant357

		Unity.Entities.ComponentTypeHandle`1<ProjectM.MapCollision> componentTypeHandle31 = .GetComponentTypeHandle<ProjectM.MapCollision>()
		jobParams.MapCollisionType = constant361

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Movement> componentTypeHandle32 = .GetComponentTypeHandle<ProjectM.Movement>()
		jobParams.MovementType = constant365

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkInterpolated_Shared> componentTypeHandle33 = .GetComponentTypeHandle<ProjectM.Network.NetworkInterpolated_Shared>()
		jobParams.NetworkInterpolated_SharedType = constant369

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Stealthable> componentTypeHandle34 = .GetComponentTypeHandle<ProjectM.Stealthable>()
		jobParams.StealthableType = constant373

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TargetDirection> componentTypeHandle35 = .GetComponentTypeHandle<ProjectM.TargetDirection>()
		jobParams.TargetDirectionType = constant377

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Torture> componentTypeHandle36 = .GetComponentTypeHandle<ProjectM.Torture>()
		jobParams.TortureType = constant381

		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitLevel> componentTypeHandle37 = .GetComponentTypeHandle<ProjectM.UnitLevel>()
		jobParams.UnitLevelType = constant385

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Vision> componentTypeHandle38 = .GetComponentTypeHandle<ProjectM.Vision>()
		jobParams.VisionType = constant388

		Unity.Entities.BufferTypeHandle`1<ProjectM.AbilityGroupSlotBuffer> bufferTypeHandle9 = .GetBufferTypeHandle<ProjectM.AbilityGroupSlotBuffer>()
		jobParams.AbilityGroupSlotBufferType = constant392

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferTypeHandle10 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		jobParams.Snapshot_AbilityGroupSlotBufferType = constant396

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleRoofOrnaments> componentTypeHandle39 = .GetComponentTypeHandle<ProjectM.CastleBuilding.CastleRoofOrnaments>()
		jobParams.CastleRoofOrnamentsType = constant400

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Sequencer.SpawnSequenceForEntity> componentTypeHandle40 = .GetComponentTypeHandle<ProjectM.Sequencer.SpawnSequenceForEntity>()
		jobParams.SpawnSequenceForEntityType = constant404

		Unity.Entities.ComponentTypeHandle`1<ProjectM.SpellMovement> componentTypeHandle41 = .GetComponentTypeHandle<ProjectM.SpellMovement>()
		jobParams.SpellMovementType = constant408

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityOwner> componentTypeHandle42 = .GetComponentTypeHandle<ProjectM.AbilityOwner>()
		jobParams.AbilityOwnerType = constant412

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> componentTypeHandle43 = .GetComponentTypeHandle<Unity.Transforms.Rotation>()
		jobParams.RotationType = constant416

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle44 = .GetComponentTypeHandle<Unity.Transforms.Translation>()
		jobParams.TranslationType = constant420

		Unity.Entities.ComponentTypeHandle`1<ProjectM.ClanTeam> componentTypeHandle45 = .GetComponentTypeHandle<ProjectM.ClanTeam>()
		jobParams.ClanTeamType = constant424

		Unity.Entities.BufferTypeHandle`1<ProjectM.TeamAllies> bufferTypeHandle11 = .GetBufferTypeHandle<ProjectM.TeamAllies>()
		jobParams.TeamAlliesType = constant427

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_TeamAllies> bufferTypeHandle12 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_TeamAllies>()
		jobParams.Snapshot_TeamAlliesType = constant430

		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitSpawnerstation> componentTypeHandle46 = .GetComponentTypeHandle<ProjectM.UnitSpawnerstation>()
		jobParams.UnitSpawnerstationType = constant432

		Unity.Entities.BufferTypeHandle`1<ProjectM.RefinementstationRecipesBuffer> bufferTypeHandle13 = .GetBufferTypeHandle<ProjectM.RefinementstationRecipesBuffer>()
		jobParams.RefinementstationRecipesBufferType = constant435

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> bufferTypeHandle14 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		jobParams.Snapshot_RefinementstationRecipesBufferType = constant438

		Unity.Entities.BufferTypeHandle`1<ProjectM.SpawnedUnitsBuffer> bufferTypeHandle15 = .GetBufferTypeHandle<ProjectM.SpawnedUnitsBuffer>()
		jobParams.SpawnedUnitsBufferType = constant440

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferTypeHandle16 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		jobParams.Snapshot_SpawnedUnitsBufferType = constant443

		Unity.Entities.ComponentTypeHandle`1<ProjectM.UserTeam> componentTypeHandle47 = .GetComponentTypeHandle<ProjectM.UserTeam>()
		jobParams.UserTeamType = constant446

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityTarget> componentTypeHandle48 = .GetComponentTypeHandle<ProjectM.AbilityTarget>()
		jobParams.AbilityTargetType = constant449

		Unity.Entities.ComponentTypeHandle`1<ProjectM.SpellTarget> componentTypeHandle49 = .GetComponentTypeHandle<ProjectM.SpellTarget>()
		jobParams.SpellTargetType = constant452

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Gameplay.Scripting.RotateOverTimeData> componentTypeHandle50 = .GetComponentTypeHandle<ProjectM.Gameplay.Scripting.RotateOverTimeData>()
		jobParams.RotateOverTimeDataType = constant455

		Unity.Entities.ComponentTypeHandle`1<ProjectM.MapIconPosition> componentTypeHandle51 = .GetComponentTypeHandle<ProjectM.MapIconPosition>()
		jobParams.MapIconPositionType = constant458

		Unity.Entities.ComponentTypeHandle`1<ProjectM.MapIconTargetEntity> componentTypeHandle52 = .GetComponentTypeHandle<ProjectM.MapIconTargetEntity>()
		jobParams.MapIconTargetEntityType = constant461

		Unity.Entities.ComponentTypeHandle`1<ProjectM.WaypointMapIcon> componentTypeHandle53 = .GetComponentTypeHandle<ProjectM.WaypointMapIcon>()
		jobParams.WaypointMapIconType = constant464

		Unity.Entities.ComponentTypeHandle`1<ProjectM.JumpFromCliffsTravelBuff> componentTypeHandle54 = .GetComponentTypeHandle<ProjectM.JumpFromCliffsTravelBuff>()
		jobParams.JumpFromCliffsTravelBuffType = constant467

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DestroyAfterDuration> componentTypeHandle55 = .GetComponentTypeHandle<ProjectM.DestroyAfterDuration>()
		jobParams.DestroyAfterDurationType = constant470

		Unity.Entities.ComponentTypeHandle`1<ProjectM.LastTranslation> componentTypeHandle56 = .GetComponentTypeHandle<ProjectM.LastTranslation>()
		jobParams.LastTranslationType = constant473

		Unity.Entities.BufferTypeHandle`1<ProjectM.ResearchBuffer> bufferTypeHandle17 = .GetBufferTypeHandle<ProjectM.ResearchBuffer>()
		jobParams.ResearchBufferType = constant475

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.Snapshot_ResearchBuffer> bufferTypeHandle18 = .GetBufferTypeHandle<ProjectM.Network.Snapshot_ResearchBuffer>()
		jobParams.Snapshot_ResearchBufferType = constant478

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PlacementDestroyData> componentTypeHandle57 = .GetComponentTypeHandle<ProjectM.PlacementDestroyData>()
		jobParams.PlacementDestroyDataType = constant481

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared> componentTypeHandle58 = .GetComponentTypeHandle<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()
		jobParams.Script_Wounded_DataSharedType = constant484

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared> componentTypeHandle59 = .GetComponentTypeHandle<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void OnUpdate()
		System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeValues = this._NetworkSnapshotTypeValues
		ulong local4 = 0
		ulong local5 = 0

		_NetworkSnapshotTypeValues.Clear()
		System.Collections.Generic.List`1<System.Int32> _NetworkSnapshotTypeIndexes = this._NetworkSnapshotTypeIndexes

		_NetworkSnapshotTypeIndexes.Clear()

		.Clear()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Collections.Generic.List`1<System.Int32> _NetworkSnapshotTypeIndexes2 = this._NetworkSnapshotTypeIndexes
		System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeValues2 = this._NetworkSnapshotTypeValues

		.GetAllUniqueSharedComponentData<ProjectM.Network.NetworkSnapshotType>(_NetworkSnapshotTypeValues2, _NetworkSnapshotTypeIndexes2) //(List`1 sharedComponentValues, List`1 sharedComponentIndices)
		System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeValues3 = this._NetworkSnapshotTypeValues
		System.Int64 local12 = 32

		while (local5 < )
		    System.Collections.Generic.List`1<System.Int32> _NetworkSnapshotTypeIndexes3 = this._NetworkSnapshotTypeIndexes
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeValues4 = this._NetworkSnapshotTypeValues
		    T[] _items = _NetworkSnapshotTypeIndexes3._items
		     local17 = _items[local12]
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = _NetworkSnapshotTypeValues4._items
		     local20 = _items2[local12]

		    .set_Item()
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeValues5 = this._NetworkSnapshotTypeValues
		    local5 += 1
		    local12 += 4
		    local12 += 2
		endwhile
        
		Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypes = this._NetworkSnapshotTypes
		throw new System.NullReferenceException()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.NetSnapshot>()

		this.SetupJob()

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()
		Unity.Entities.EntityQuery _SnapshotQuery = this._SnapshotQuery

		JobExtensions.RunWithoutJobs<ProjectM.Network.StartValueSnapshotsSystem/StartValueSnapshotsJob>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType> list = new System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType>()

		list..ctor()
		this._NetworkSnapshotTypeValues = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this._NetworkSnapshotTypeIndexes = list2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StartValueSnapshotsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


