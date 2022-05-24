Type: ProjectM.ShowTileCollisionSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowTileCollision,ProjectM.ShowTileCollisionSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowTileCollisionSystem/GridIsActive
		ProjectM.ShowTileCollisionSystem/ShowTileCollisionJob
		ProjectM.ShowTileCollisionSystem/<>c
		ProjectM.ShowTileCollisionSystem/<GetFlags>d__5

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _DrawQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DCB50
		Ram Offset 0x1847dd750
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DCCD0
		Ram Offset 0x1847dd8d0
		Virtual Method Slot: 16

	Method: GetFlags:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<System.Enum>
		File Offset 0x047DCAE0
		Ram Offset 0x1847dd6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.Enum
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047DD340
		Ram Offset 0x1847ddf40
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047DCC90
		Ram Offset 0x1847dd890
		Virtual Method Slot: 4
