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
		File Offset 0x01E1FAA0
		Ram Offset 0x181e20ca0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E1FC10
		Ram Offset 0x181e20e10
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1FFC0
		Ram Offset 0x181e211c0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E1FB50
		Ram Offset 0x181e20d50
		Virtual Method Slot: 4
