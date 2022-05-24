Type: ProjectM.Terrain.FluffDisableSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.FluffDisableSystem/BatchedFluffDisabledComponent

	Field: _AllBatchedFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DisableBatchedFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EnableBatchedFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032E0020
		Ram Offset 0x1832e1220
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032E0210
		Ram Offset 0x1832e1410
		Virtual Method Slot: 13

	Method: HandleFluffDisabling:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0298F360
		Ram Offset 0x182990560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: disableFluffQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: enableFluffQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 2:
			Name: allFluffQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: .ctor:
		Accessibility: Public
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
