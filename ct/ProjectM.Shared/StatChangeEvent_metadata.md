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
		File Offset 0x022BC880
		Ram Offset 0x1822bda80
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
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 65535

	Method: HasFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BC870
		Ram Offset 0x1822bda70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.StatChangeFlag
			Default Value: 
	Method: CreateStatChangeEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x022BC650
		Ram Offset 0x1822bd850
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
		File Offset 0x022BC750
		Ram Offset 0x1822bd950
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
		File Offset 0x022BC570
		Ram Offset 0x1822bd770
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