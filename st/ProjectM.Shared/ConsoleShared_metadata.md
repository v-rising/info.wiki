Type: ProjectM.ConsoleShared:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetLocalUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C7CE0
		Ram Offset 0x1813c88e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: TryGetLocalCharacter:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C7BD0
		Ram Offset 0x1813c87d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: CreateOrDestroySingleton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: shouldBeEnabled
			Type: System.Boolean
			Default Value: 
	Method: AppendUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C75D0
		Ram Offset 0x1813c81d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: includeDisconnected
			Type: System.Boolean
			Default Value: 
	Method: IsDebug:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

	Method: IsEditor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535
