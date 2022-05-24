Type: ProjectM.HitColliderCast:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Nested Types:
		ProjectM.HitColliderCast/CollisionCastOnSpawn
		ProjectM.HitColliderCast/CollisionCastOnUpdate
		ProjectM.HitColliderCast/CollisionCastOnDestroy

	Field: CollisionCheckType
		Type: ProjectM.CollisionTrigger
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Cone_Radius
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Cone_Angle
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Box_Width
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Box_Height
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Box_Length
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Circle_Radius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: InnerCircle_Radius
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PrimaryFilterFlags
		Type: ProjectM.Physics.CollisionFilterFlags
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Shape
		Type: ProjectM.CollisionShape
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PrioritySettings
		Type: ProjectM.AoEFilterSettings
		Offset in Defining Type: 0x34
		Has Default: False

	Field: PrimaryTargets_Count
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SecondaryTargets_Count
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ContiniousCollision
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: IncludeDirectionalShield
		Type: System.Boolean
		Offset in Defining Type: 0x51
		Has Default: False

	Field: IncludeTerrain
		Type: System.Boolean
		Offset in Defining Type: 0x52
		Has Default: False

	Field: CanHitThroughBlockSpellCollision
		Type: System.Boolean
		Offset in Defining Type: 0x53
		Has Default: False

	Field: IgnoreImmaterial
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: TriggerType
		Type: ProjectM.CollisionTrigger
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Handled
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: AfterDuration
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TerrainColliderModifier
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Method: get_TotalTargets:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA3B20
		Ram Offset 0x181fa4d20
		Virtual Method Slot: 65535
