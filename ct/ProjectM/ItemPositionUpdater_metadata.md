Type: ProjectM.ItemPositionUpdater:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ItemPositionUpdater/MoveExternalInventoryJob
		ProjectM.ItemPositionUpdater/MoveInventoryItemsJob
		ProjectM.ItemPositionUpdater/MoveEquipmentJob

	Static Field: FRAME_RATE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: UPDATE_FREQUENCY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: _MoveExternalInventoryJobQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MoveExternalInventoryJobChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MoveInventoryItemsJobQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MoveInventoryItemsJobChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _MoveEquipmentJobQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _MoveEquipmentJobChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0296B330
		Ram Offset 0x18296c530
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0296B540
		Ram Offset 0x18296c740
		Virtual Method Slot: 13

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
