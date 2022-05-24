Type: RandomLocalizationKeys:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Field: Data
		Type: RandomLocalizationKeysData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LocalizedValidNameResults
		Type: System.Collections.Generic.List`1<LocalizedValidNameResult>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ItemCraftedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AlreadyLearnedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RequirementsNotMetKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: BloodConsumableKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: PlayerPvPToggleOnKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: PlayerPvPToggleOffKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: CastlePvPToggleOnKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CastlePvPToggleOffKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Method: GetLocalizationKey:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x01207930
		Ram Offset 0x181208530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statType
			Type: ProjectM.UnitStatType
			Default Value: 
	Method: TryGetLocalizationKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01207A60
		Ram Offset 0x181208660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nameResult
			Type: Project.Shared.ValidNameResult
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
