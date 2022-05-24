Type: ProjectM.UI.LinksHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: LinkElementSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LinkElementParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LinkElementPrefab
		Type: ProjectM.UI.LinksHUDElement
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MenuData
		Type: ProjectM.UI.LinksHUDDataArray
		Offset in Defining Type: 0x40
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010668D0
		Ram Offset 0x1810674d0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
