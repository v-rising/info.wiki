Type: ProjectM.Bootstrap:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.ICustomBootstrap

	Nested Types:
		ProjectM.Bootstrap/<>c

	Field: DefaultWorldName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EditorWorldName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Unity.Entities.ICustomBootstrap.Initialize:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x027AFD60
		Ram Offset 0x1827b0f60
		Virtual Method Slot: 4

		Parameter 0:
			Name: defaultWorldName
			Type: System.String
			Default Value: 
	Method: GetAllSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<System.Type>
		File Offset 0x027AFD00
		Ram Offset 0x1827b0f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requireExecuteAlways
			Type: System.Boolean
			Default Value: 
	Method: FindWorldType:
		Accessibility: Private
		Return Type: ProjectM.WorldType
		File Offset 0x027AFAD0
		Ram Offset 0x1827b0cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: systems
			Type: System.Collections.Generic.IEnumerable`1<System.Type>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B0220
		Ram Offset 0x1827b1420
		Virtual Method Slot: 65535
