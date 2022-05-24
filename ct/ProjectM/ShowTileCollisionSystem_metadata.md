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
		File Offset 0x01E22750
		Ram Offset 0x181e23950
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E228D0
		Ram Offset 0x181e23ad0
		Virtual Method Slot: 16

	Method: GetFlags:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<System.Enum>
		File Offset 0x01E226E0
		Ram Offset 0x181e238e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.Enum
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E22F40
		Ram Offset 0x181e24140
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E22890
		Ram Offset 0x181e23a90
		Virtual Method Slot: 4
