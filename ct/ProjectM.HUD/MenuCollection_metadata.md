Type: ProjectM.UI.MenuCollection:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: MenuButtons
		Type: System.Collections.Generic.List`1<ProjectM.UI.MenuButtonData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MenuButtonPrefab
		Type: ProjectM.UI.MenuButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ButtonsParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InstancedButtons
		Type: System.Collections.Generic.List`1<ProjectM.UI.MenuButton>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Awake:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E003C0
		Ram Offset 0x181e015c0
		Virtual Method Slot: 65535

	Method: RequirementMet:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E00560
		Ram Offset 0x181e01760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirement
			Type: ProjectM.UI.MenuEntryRequirement
			Default Value: 
	Method: SelectFirst:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00780
		Ram Offset 0x181e01980
		Virtual Method Slot: 65535
