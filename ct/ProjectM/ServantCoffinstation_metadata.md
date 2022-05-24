Type: ProjectM.ServantCoffinstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: State
		Type: ProjectM.ServantCoffinState
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ConvertFromUnit
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ConvertToUnit
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BloodQuality
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ConvertionProgress
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ServantName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ConnectedServant
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x54
		Has Default: False

	Field: RecuperateEndTime
		Type: System.Double
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Injury
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ConnectedServantState
		Type: ProjectM.Behaviours.GenericEnemyState
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: ServantSeed
		Type: System.Byte
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ServantEyeColorIndex
		Type: System.Byte
		Offset in Defining Type: 0x71
		Has Default: False

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E54380
		Ram Offset 0x181e55580
		Virtual Method Slot: 65535
