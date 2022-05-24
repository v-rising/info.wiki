Type: EntityManagerExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetComponentData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x001F1280
		Ram Offset 0x1801f1e80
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
		File Offset 0x001F0280
		Ram Offset 0x1801f0e80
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
		File Offset 0x001F0260
		Ram Offset 0x1801f0e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 