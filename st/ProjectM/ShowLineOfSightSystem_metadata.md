Type: ProjectM.ShowLineOfSightSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowLineOfSight,ProjectM.ShowLineOfSightSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowLineOfSightSystem/GridIsActive
		ProjectM.ShowLineOfSightSystem/ShowLineOfSightJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _DrawQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_33
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047D9EA0
		Ram Offset 0x1847daaa0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DA010
		Ram Offset 0x1847dac10
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047DA3C0
		Ram Offset 0x1847dafc0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047D9F50
		Ram Offset 0x1847dab50
		Virtual Method Slot: 4
