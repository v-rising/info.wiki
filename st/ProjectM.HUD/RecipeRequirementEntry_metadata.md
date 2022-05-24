Type: RecipeRequirementEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Field: AmountText
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ItemNameText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ItemIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: RequirementMetColor
		Type: UnityEngine.Color32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: RequirementNotMetColor
		Type: UnityEngine.Color32
		Offset in Defining Type: 0x8C
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F90820
		Ram Offset 0x180f91420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirementData
			Type: CostData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F909B0
		Ram Offset 0x180f915b0
		Virtual Method Slot: 65535
