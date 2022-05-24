Type: ProjectM.TryCastResultData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Ability
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilityGroup
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Result
		Type: ProjectM.TryCastResult
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CustomKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Set:
		Accessibility: Public
		Return Type: ProjectM.TryCastResultData
		File Offset 0x01DBFDA0
		Ram Offset 0x181dc0fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.TryCastResult
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 