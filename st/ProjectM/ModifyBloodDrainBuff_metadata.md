Type: ProjectM.ModifyBloodDrainBuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AffectBloodValue
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BloodValue
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: IgnoreIdleDrainModId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ModificationIdleId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ModificationType
		Type: ProjectM.ModificationType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ModificationPriority
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AffectIdleBloodValue
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BloodIdleValue
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ModificationIdleType
		Type: ProjectM.ModificationType
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ModificationIdlePriority
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IgnoreIdleDrainWhileActive
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False
