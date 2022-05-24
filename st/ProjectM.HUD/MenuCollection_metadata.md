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
		File Offset 0x00823F00
		Ram Offset 0x180824b00
		Virtual Method Slot: 65535

	Method: RequirementMet:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x008240A0
		Ram Offset 0x180824ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirement
			Type: ProjectM.UI.MenuEntryRequirement
			Default Value: 
	Method: SelectFirst:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008242C0
		Ram Offset 0x180824ec0
		Virtual Method Slot: 65535
