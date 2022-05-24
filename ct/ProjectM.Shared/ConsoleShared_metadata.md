Type: ProjectM.ConsoleShared:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetLocalUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D28960
		Ram Offset 0x182d29b60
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
		File Offset 0x02D28850
		Ram Offset 0x182d29a50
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
		File Offset 0x02D28250
		Ram Offset 0x182d29450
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
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535

	Method: IsEditor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535
