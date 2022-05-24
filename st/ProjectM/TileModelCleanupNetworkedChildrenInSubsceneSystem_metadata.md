Type: ProjectM.Tiles.TileModelCleanupNetworkedChildrenInSubsceneSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ChildNetworkedTileModelsToDestroy
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TileModelsWithNetworkedChildren
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC22A0
		Ram Offset 0x184bc2ea0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BC2520
		Ram Offset 0x184bc3120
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
