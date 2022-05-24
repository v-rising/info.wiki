Type: ProjectM.PatrolSpawnData:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.PatrolSpawnData/PatrolSpawnUnit
		ProjectM.PatrolSpawnData/PatrolSpawnUnitsArray

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Units
		Type: ProjectM.PatrolSpawnData/PatrolSpawnUnitsArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SingleRespawnTimer
		Type: ProjectM.UnitRespawnSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GroupRespawnTimer
		Type: ProjectM.UnitRespawnSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD8330
		Ram Offset 0x180bd8f30
		Virtual Method Slot: 65535
