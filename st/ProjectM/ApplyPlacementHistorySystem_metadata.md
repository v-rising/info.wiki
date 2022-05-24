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
		File Offset 0x049345D0
		Ram Offset 0x1849351d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04934660
		Ram Offset 0x184935260
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049346C0
		Ram Offset 0x1849352c0
		Virtual Method Slot: 13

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
