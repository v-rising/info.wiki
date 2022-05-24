Type: ProjectM.CastleBuilding.ApplyPlacementHistorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: ApplyPlacementHistoryTileModelsToCreate
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ApplyPlacementHistoryTileModelsToMove
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022CDAE0
		Ram Offset 0x1822cece0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022CDB70
		Ram Offset 0x1822ced70
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022CDBD0
		Ram Offset 0x1822cedd0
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
