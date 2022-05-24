Type: EntityManagerExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetComponentData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01608710
		Ram Offset 0x181609910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01607790
		Ram Offset 0x181608990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 
	Method: GetComponentObject:
		Accessibility: Public
		Return Type: T
		File Offset 0x01607770
		Ram Offset 0x181608970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 