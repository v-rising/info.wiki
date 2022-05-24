Type: ProjectM.GameplayEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpellSource
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpellTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OriginPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0189B580
		Ram Offset 0x18189c180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: id
			Type: ProjectM.GameplayEventId
			Default Value: 
		Parameter 2:
			Name: spellSource
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: entityOwner
			Type: ProjectM.EntityOwner
			Default Value: 
		Parameter 4:
			Name: spellTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: originPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 7:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 8:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 9:
			Name: callerLineNumber
			Type: System.Int32
			Default Value: -1