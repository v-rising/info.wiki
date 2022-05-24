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
		File Offset 0x01811190
		Ram Offset 0x181811d90
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01811380
		Ram Offset 0x181811f80
		Virtual Method Slot: 13

	Method: HandleFluffDisabling:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A4A190
		Ram Offset 0x181a4ad90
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
