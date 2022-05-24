Type: RefinementstationRecipeEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		RefinementstationRecipeEntry/Data

	Static Field: _InputData
		Type: System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _OutputData
		Type: System.Collections.Generic.List`1<ProjectM.UI.RefinementstationRecipeItem/Data>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RecipeName
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: New
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: NotUnlockedIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: NotUnlockedBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x90
		Has Default: False

	Field: InputSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: OutputSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem,ProjectM.UI.RefinementstationRecipeItem/Data>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RecipeItemPrefab
		Type: ProjectM.UI.RefinementstationRecipeItem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: InputParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: OutputParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Sprite_NotUnlocked_Servant
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Sprite_NotUnlocked_Tech
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Alpha_NotUnlocked
		Type: System.Byte
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: StandardColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: HilightColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: IsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F116F0
		Ram Offset 0x180f122f0
		Virtual Method Slot: 4

	Method: TryGetHoveredItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F11890
		Ram Offset 0x180f12490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredItemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F110D0
		Ram Offset 0x180f11cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: RefinementstationRecipeEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: RefinementstationRecipeEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry, RefinementstationRecipeEntry/Data>
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F10F10
		Ram Offset 0x180f11b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: IsHilighted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F11050
		Ram Offset 0x180f11c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry, RefinementstationRecipeEntry/Data>
			Default Value: 
		Parameter 2:
			Name: entry
			Type: RefinementstationRecipeEntry
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F11AF0
		Ram Offset 0x180f126f0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F11A30
		Ram Offset 0x180f12630
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F11950
		Ram Offset 0x180f12550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RefinementstationRecipeItem
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RefinementstationRecipeItem/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__18_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F119C0
		Ram Offset 0x180f125c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RefinementstationRecipeItem
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RefinementstationRecipeItem/Data
			Default Value: 