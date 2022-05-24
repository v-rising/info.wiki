Type: ProjectM.DestroyTagChildrenSystemBase:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CB3B0
		Ram Offset 0x1849cbfb0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CB4E0
		Ram Offset 0x1849cc0e0
		Virtual Method Slot: 13

	Method: DestroyChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CAE40
		Ram Offset 0x1849cba40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
