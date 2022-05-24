Type: ProjectM.Behaviours.BehaviourTreeJobData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SpawnBarrier
		Type: EntityCommandBufferSafe/ParallelWriter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PostUpdateBarrier
		Type: EntityCommandBufferSafe/ParallelWriter
		Offset in Defining Type: 0x10
		Has Default: False

	Field: GetAiDamageTakenEvent
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiDamageTakenEvent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GetAiPrioritization_State
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiPrioritization_State>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: GetRotation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: GetFollower
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: GetHealth
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: GetMapCollision
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: GetIsSpellControlled
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: GetServantConnectedCoffin
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantConnectedCoffin>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: GetCastleHeartConnection
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection>
		Offset in Defining Type: 0x120
		Has Default: False

	Field: GetPylonstation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: GetMiscAiGameplayData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData>
		Offset in Defining Type: 0x160
		Has Default: False

	Field: GetTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
		Offset in Defining Type: 0x180
		Has Default: False

	Field: GetGainAlertByVicinity
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.GainAlertByVicinity>
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: GetAlertModifiers
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers>
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: GetFactionReference
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.FactionReference>
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: GetDead
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
		Offset in Defining Type: 0x200
		Has Default: False

	Field: GetStealthable
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Stealthable>
		Offset in Defining Type: 0x220
		Has Default: False

	Field: GetPrefabGUID
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x240
		Has Default: False

	Field: GetGlobalCooldown
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.GlobalCooldown>
		Offset in Defining Type: 0x260
		Has Default: False

	Field: GetAbilityGroupComboState
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
		Offset in Defining Type: 0x280
		Has Default: False

	Field: GetVelocity
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity>
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: GetPathfinder
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.Pathfinder>
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: GetGenericCombatMovementData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.GenericCombatMovementData>
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: GetLocalToWorld
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
		Offset in Defining Type: 0x300
		Has Default: False

	Field: GetServantInteractPointLocalTransform
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantInteractPointLocalTransform>
		Offset in Defining Type: 0x320
		Has Default: False

	Field: GetSpawnTransform
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnTransform>
		Offset in Defining Type: 0x340
		Has Default: False

	Field: GetAbilityGroupSlot
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
		Offset in Defining Type: 0x360
		Has Default: False

	Field: GetAiMoveSpeeds
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMoveSpeeds>
		Offset in Defining Type: 0x380
		Has Default: False

	Field: GetCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: GetAiPointOfInterest
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiPointOfInterest>
		Offset in Defining Type: 0x3C0
		Has Default: False

	Field: GetImprisoned
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Imprisoned>
		Offset in Defining Type: 0x3E0
		Has Default: False

	Field: GetChunkLineOfSight
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight>
		Offset in Defining Type: 0x400
		Has Default: False

	Field: GetChunkGameplayHeights
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights>
		Offset in Defining Type: 0x428
		Has Default: False

	Field: GetCastOptionStateBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.CastOptionStateBuffer>
		Offset in Defining Type: 0x450
		Has Default: False

	Field: GetMinionBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.MinionBuffer>
		Offset in Defining Type: 0x478
		Has Default: False

	Field: GetAbilityStateBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
		Offset in Defining Type: 0x4A0
		Has Default: False

	Field: GetAiMove_Shared
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMove_Shared>
		Offset in Defining Type: 0x4C8
		Has Default: False

	Field: GetAiMove_Server
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMove_Server>
		Offset in Defining Type: 0x4E8
		Has Default: False

	Field: GetAbilityBar_Shared
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared>
		Offset in Defining Type: 0x508
		Has Default: False

	Field: GetAbilityCooldownState
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState>
		Offset in Defining Type: 0x528
		Has Default: False

	Field: GetAggroConsumer
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer>
		Offset in Defining Type: 0x548
		Has Default: False

	Field: GetEvaluateCastOptionsRequest
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.EvaluateCastOptionsRequest>
		Offset in Defining Type: 0x568
		Has Default: False

	Field: GetPathRequest
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.PathRequest>
		Offset in Defining Type: 0x588
		Has Default: False

	Field: GetLastPathRequest
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.LastPathRequest>
		Offset in Defining Type: 0x5A8
		Has Default: False

	Field: GetEntityInput
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput>
		Offset in Defining Type: 0x5C8
		Has Default: False

	Field: GetTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x5E8
		Has Default: False

	Field: GetLastTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation>
		Offset in Defining Type: 0x608
		Has Default: False

	Field: GetMovement
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement>
		Offset in Defining Type: 0x628
		Has Default: False

	Field: GetServantAssignedWorkstation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantAssignedWorkstation>
		Offset in Defining Type: 0x648
		Has Default: False

	Field: GetWorkstationAssignedServant
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.WorkstationAssignedServant>
		Offset in Defining Type: 0x668
		Has Default: False

	Field: GetAggroBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer>
		Offset in Defining Type: 0x688
		Has Default: False

	Field: GetAlertBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AlertBuffer>
		Offset in Defining Type: 0x6B0
		Has Default: False

	Field: GetPathBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathBuffer>
		Offset in Defining Type: 0x6D8
		Has Default: False

	Field: GetUnsmoothedPathBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.UnsmoothedPathBuffer>
		Offset in Defining Type: 0x700
		Has Default: False

	Field: GetPathRequestFilledSegmentBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>
		Offset in Defining Type: 0x728
		Has Default: False

	Field: GetPathRequestSolveDebugBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>
		Offset in Defining Type: 0x750
		Has Default: False

	Field: GetAbilityGroupSlotBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
		Offset in Defining Type: 0x778
		Has Default: False

	Field: GetFloatModificationBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer>
		Offset in Defining Type: 0x7A0
		Has Default: False

	Field: GetBehaviourTreeState
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState>
		Offset in Defining Type: 0x7C8
		Has Default: False

	Field: CastleWorkstationEntitites
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x7E8
		Has Default: False

	Field: AiDamageTakenEventEntities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x7F8
		Has Default: False

	Field: TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0x808
		Has Default: False

	Field: PathfindingTerrainDataBuffersReadOnly
		Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
		Offset in Defining Type: 0x818
		Has Default: False

	Field: Collision
		Type: ProjectM.CollisionDetection
		Offset in Defining Type: 0x868
		Has Default: False

	Field: DeltaTime
		Type: System.Single
		Offset in Defining Type: 0x878
		Has Default: False

	Field: ElapsedTime
		Type: System.Double
		Offset in Defining Type: 0x880
		Has Default: False

	Field: ServerFrame
		Type: System.Int32
		Offset in Defining Type: 0x888
		Has Default: False

	Field: AiDebugEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x88C
		Has Default: False

	Field: CooldownsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x88D
		Has Default: False

	Field: BuildingFloorTerritoryDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x88E
		Has Default: False

	Field: TimeOfDay
		Type: ProjectM.TimeOfDay
		Offset in Defining Type: 0x890
		Has Default: False

	Field: PrefabLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x898
		Has Default: False

	Field: FactionLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction>
		Offset in Defining Type: 0x8A8
		Has Default: False

	Field: PlacementSpatialLookupParams
		Type: ProjectM.Tiles.SpatialLookupParams
		Offset in Defining Type: 0x8B8
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0x908
		Has Default: False

	Field: Randoms
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.Random>
		Offset in Defining Type: 0xA08
		Has Default: False

	Field: ThreadId
		Type: System.Int32
		Offset in Defining Type: 0xA18
		Has Default: False

	Field: ProfilingParams
		Type: ProjectM.Behaviours.BehaviourTreePartials/BehaviourTreeProfilingParams
		Offset in Defining Type: 0xA1C
		Has Default: False

	Method: GetRandom:
		Accessibility: Public
		Return Type: Unity.Mathematics.Random
		File Offset 0x02693960
		Ram Offset 0x182694b60
		Virtual Method Slot: 65535

	Method: SetRandom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02693980
		Ram Offset 0x182694b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 