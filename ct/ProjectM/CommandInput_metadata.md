Type: ProjectM.Network.CommandInput:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: UserEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ControlledEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Command
		Type: ProjectM.Network.InputCommandBufferElement
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CurrentFrame
		Type: System.Int32
		Offset in Defining Type: 0x140
		Has Default: False

	Field: MountData
		Type: ProjectM.Network.ConstantCommandMountData
		Offset in Defining Type: 0x144
		Has Default: False

	Field: Velocity
		Type: ProjectM.Velocity
		Offset in Defining Type: 0x170
		Has Default: False

	Field: MoveVelocity
		Type: ProjectM.MoveVelocity
		Offset in Defining Type: 0x17C
		Has Default: False

	Field: Translation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LastTranslation
		Type: ProjectM.LastTranslation
		Offset in Defining Type: 0x18C
		Has Default: False

	Field: Rotation
		Type: Unity.Transforms.Rotation
		Offset in Defining Type: 0x198
		Has Default: False

	Field: AimData
		Type: ProjectM.EntityAimData
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: CurrentMapData
		Type: ProjectM.Tiles.TileMapCollisionMath/MapData
		Offset in Defining Type: 0x220
		Has Default: False

	Field: CollisionDetection
		Type: ProjectM.CollisionDetection
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: GetMapCollision
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision>
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: GetCollisionRadius
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius>
		Offset in Defining Type: 0x300
		Has Default: False

	Field: GetDynamicCollision
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision>
		Offset in Defining Type: 0x320
		Has Default: False

	Field: GetImmaterial
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial>
		Offset in Defining Type: 0x340
		Has Default: False

	Field: GetTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x360
		Has Default: False

	Field: GetDead
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
		Offset in Defining Type: 0x380
		Has Default: False

	Field: GetMoveStopTrigger
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger>
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: GetEntityCategory
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory>
		Offset in Defining Type: 0x3C0
		Has Default: False

	Field: GetPlayerCharacter
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter>
		Offset in Defining Type: 0x3E0
		Has Default: False

	Field: GetTileCollisionHistoryBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryElement>
		Offset in Defining Type: 0x400
		Has Default: False

	Field: GetTileGameplayHeightsHistoryBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileGameplayHeightsHistoryElement>
		Offset in Defining Type: 0x428
		Has Default: False

	Field: GetTileCollisionHistoryMetadataBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryMetadataElement>
		Offset in Defining Type: 0x450
		Has Default: False

	Field: GetInputCommandStateHistoryBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Network.InputCommandStateHistoryBufferElement>
		Offset in Defining Type: 0x478
		Has Default: False

	Field: CurveCollection
		Type: ProjectM.CurveCollection
		Offset in Defining Type: 0x4A0
		Has Default: False

	Field: MoveStopHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x4B0
		Has Default: False

	Field: DynamicCollisionCastResults
		Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
		Offset in Defining Type: 0x4C0
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamCheckerMain
		Offset in Defining Type: 0x4D0
		Has Default: False

	Field: IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x4F0
		Has Default: False

	Field: UseTileCollision
		Type: System.Boolean
		Offset in Defining Type: 0x4F1
		Has Default: False

	Field: UseDynamicCollision
		Type: System.Boolean
		Offset in Defining Type: 0x4F2
		Has Default: False
