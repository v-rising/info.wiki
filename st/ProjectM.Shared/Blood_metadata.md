Type: ProjectM.Blood:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxBlood
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Quality
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BloodType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: DefaultBloodType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LossPerSecond
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: StopDrainOnDisconnect
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DebuffPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DebuffEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SCTType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ShowBloodHUD
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: LowBloodSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LowBloodSequenceInstance
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x44
		Has Default: False

	Field: LowBloodSequenceStartFactor
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ShareVBloodAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x50
		Has Default: False

	Field: IgnoreIdleDrain
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x54
		Has Default: False
