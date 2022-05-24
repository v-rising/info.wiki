Type: ProjectM.UI.FilterCategorySettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BuildingCategories
		Type: ProjectM.UI.BuildingCategorySettingsArray
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SavedSelection
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: IsDev
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: GetAssetGUID:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x00FB9C60
		Ram Offset 0x180fba860
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
