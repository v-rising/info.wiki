Type: ProjectM.StatChangeEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: StatChangeEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Source
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: StatType
		Type: ProjectM.StatType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Change
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: OriginalChange
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StatChangeFlags
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD9130
		Ram Offset 0x180bd9d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statChangeEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: statType
			Type: ProjectM.StatType
			Default Value: 
		Parameter 3:
			Name: change
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: statChangeFlags
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateDefaultStatChangeFlags:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 65535

	Method: HasFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD9120
		Ram Offset 0x180bd9d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.StatChangeFlag
			Default Value: 
	Method: CreateStatChangeEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00BD8F00
		Ram Offset 0x180bd9b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: statType
			Type: ProjectM.StatType
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: change
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: statChangeFlags
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateStatChangeEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00BD9000
		Ram Offset 0x180bd9c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe/ParallelWriter
			Default Value: 
		Parameter 1:
			Name: statType
			Type: ProjectM.StatType
			Default Value: 
		Parameter 2:
			Name: jobIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: change
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: statChangeFlags
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateStatChangeEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00BD8E20
		Ram Offset 0x180bd9a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: statType
			Type: ProjectM.StatType
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: change
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: statChangeFlags
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 