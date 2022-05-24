Type: ProjectM.Repairstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpawnOnRepairPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TransferTeamToRepairerTeam
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ClaimCastleAreaOnRepair
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: PlaySequenceOnRepair
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x8
		Has Default: False
