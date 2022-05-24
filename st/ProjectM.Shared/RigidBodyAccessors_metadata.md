Type: ProjectM.RigidBodyAccessors:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.RigidBodyAccessors/ChunkData
		ProjectM.RigidBodyAccessors/EntityAccessors

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LocalToWorldType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ParentType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Parent>
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PositionType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RotationType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation>
		Offset in Defining Type: 0x34
		Has Default: False

	Field: PhysicsColliderType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Physics.PhysicsCollider>
		Offset in Defining Type: 0x44
		Has Default: False

	Field: PhysicsCustomTagsType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Physics.PhysicsCustomTags>
		Offset in Defining Type: 0x54
		Has Default: False

	Method: GetChunkData:
		Accessibility: Public
		Return Type: ProjectM.RigidBodyAccessors/ChunkData
		File Offset 0x01213DB0
		Ram Offset 0x1812149b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessors
			Type: ProjectM.RigidBodyAccessors
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
	Method: CreateRigidBody:
		Accessibility: Public
		Return Type: Unity.Physics.RigidBody
		File Offset 0x01213750
		Ram Offset 0x181214350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkData
			Type: ProjectM.RigidBodyAccessors/ChunkData
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CreateRigidBody:
		Accessibility: Public
		Return Type: Unity.Physics.RigidBody
		File Offset 0x012139C0
		Ram Offset 0x1812145c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityAccessors
			Type: ProjectM.RigidBodyAccessors/EntityAccessors
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 