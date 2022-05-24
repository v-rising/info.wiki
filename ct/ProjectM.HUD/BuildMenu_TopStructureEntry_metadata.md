Type: ProjectM.UI.BuildMenu_TopStructureEntry:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.BuildMenu_TopStructureEntry/<>c__DisplayClass26_0

	Field: GroupEntryPrefab
		Type: ProjectM.UI.BuildMenu_StructureEntry
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Primary
		Type: ProjectM.UI.BuildMenu_StructureEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Delimiter
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AmountText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CastleLimitText
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: GroupIcon
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DisabledAlpha
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <Hovered>k__BackingField
		Type: ProjectM.UI.BuildMenu_StructureEntry
		Offset in Defining Type: 0x60
		Has Default: False

	Field: UnlockedChildren
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: OnStructureClicked
		Type: System.Action`1<ProjectM.UI.BuildMenu_StructureEntry>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: OnGroupClicked
		Type: System.Action
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SubEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_StructureEntry>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <DelimiterRectTransform>k__BackingField
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <LayoutGroup>k__BackingField
		Type: UnityEngine.UI.HorizontalLayoutGroup
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x98
		Has Default: False

	Method: get_Hovered:
		Accessibility: Public
		Return Type: ProjectM.UI.BuildMenu_StructureEntry
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_Hovered:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.BuildMenu_StructureEntry
			Default Value: 
	Method: get_DelimiterRectTransform:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: set_DelimiterRectTransform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.RectTransform
			Default Value: 
	Method: get_LayoutGroup:
		Accessibility: Public
		Return Type: UnityEngine.UI.HorizontalLayoutGroup
		File Offset 0x00C82C00
		Ram Offset 0x180c83e00
		Virtual Method Slot: 65535

	Method: set_LayoutGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82B20
		Ram Offset 0x180c83d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UI.HorizontalLayoutGroup
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FFF20
		Ram Offset 0x182701120
		Virtual Method Slot: 65535

	Method: UpdateHovered:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02700D80
		Ram Offset 0x182701f80
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02700200
		Ram Offset 0x182701400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.BuildMenu_TopStructureEntry_Data
			Default Value: 
		Parameter 1:
			Name: selectedGroup
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: selectedStructure
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ContainsBlueprint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02700050
		Ram Offset 0x182701250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02700F00
		Ram Offset 0x182702100
		Virtual Method Slot: 65535

	Method: <Awake>b__24_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02700D10
		Ram Offset 0x182701f10
		Virtual Method Slot: 65535
