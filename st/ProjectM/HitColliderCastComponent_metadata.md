Type: ProjectM.HitColliderCastComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CollisionTrigger
		Type: ProjectM.CollisionTrigger
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AfterDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Shape
		Type: ProjectM.CollisionShape
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MultiTargets
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PrimaryTargets_Count
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SecondaryTargets_Count
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PrioritySettings
		Type: ProjectM.AoEFilterSettingsAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PrimaryFilterFlags
		Type: ProjectM.Physics.CollisionFilterFlags
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Cone_Radius
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: Cone_Angle
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Box_Width
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: Box_Length
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Box_Height
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ShapeOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Circle_Radius
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: OuterCircle_Radius
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: InnerCircle_Radius
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: ContiniousCollisionCheck
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: IgnoreDirectionalShield
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: CanHitThroughBlockSpellCollision
		Type: System.Boolean
		Offset in Defining Type: 0x6A
		Has Default: False

	Field: IgnoreImmaterial
		Type: System.Boolean
		Offset in Defining Type: 0x6B
		Has Default: False

	Field: IncludeTerrain
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: TerrainColliderModifier
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04877EE0
		Ram Offset 0x184878ae0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04878230
		Ram Offset 0x184878e30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04878420
		Ram Offset 0x184879020
		Virtual Method Slot: 65535
