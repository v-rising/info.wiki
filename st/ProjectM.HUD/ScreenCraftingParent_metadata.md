Type: ProjectM.UI.ScreenCraftingParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Crafting
		Type: ProjectM.UI.CraftingProgress
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Keys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Method: SetActive:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F28FC0
		Ram Offset 0x180f29bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F29000
		Ram Offset 0x180f29c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outputData
			Type: ProjectM.ManagedItemData
			Default Value: 
		Parameter 1:
			Name: recipeData
			Type: ProjectM.RecipeData
			Default Value: 
		Parameter 2:
			Name: craftAction
			Type: ProjectM.QueuedWorkstationCraftAction
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
