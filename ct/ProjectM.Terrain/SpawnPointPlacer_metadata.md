Type: ProjectM.SpawnPointPlacer:
	Base Class: 
		ProjectM.SpawnPointAuthoring

	Interfaces:

	Field: SpawnTableAsset
		Type: ProjectM.SpawnTableAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitSpawn
		Type: ProjectM.UnitSpawnAuthoring
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnRegionColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EnableGizmoDrawer
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: GetSpawnTableAsset:
		Accessibility: Family
		Return Type: ProjectM.SpawnTableAsset
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 5

	Method: GetUnitSpawn:
		Accessibility: Family
		Return Type: ProjectM.UnitSpawnAuthoring
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 6

	Method: GetColor:
		Accessibility: Family
		Return Type: UnityEngine.Color
		File Offset 0x02A24430
		Ram Offset 0x182a25630
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
