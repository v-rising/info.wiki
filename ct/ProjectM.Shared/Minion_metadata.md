Type: ProjectM.Minion:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MasterDeathAction
		Type: ProjectM.MinionMasterDeathAction
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MasterDeathActionBuffGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnBuffsEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpawnSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SpawnEventTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PowerOverride
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BonusHealthPerOwnerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BonusPhysicalPowerPerOwnerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: BonusSpellPowerPerOwnerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IncludeInMinionCount
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TriggerMasterDeathActionOnDowned
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False
