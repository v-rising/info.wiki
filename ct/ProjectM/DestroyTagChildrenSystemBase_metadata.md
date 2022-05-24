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
		File Offset 0x0242B230
		Ram Offset 0x18242c430
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242B360
		Ram Offset 0x18242c560
		Virtual Method Slot: 13

	Method: DestroyChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0242ACC0
		Ram Offset 0x18242bec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
