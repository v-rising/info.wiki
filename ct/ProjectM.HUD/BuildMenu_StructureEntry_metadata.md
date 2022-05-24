Type: ProjectM.UI.BuildMenu_StructureEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Field: NameText
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Highlighted
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Amount
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: DisabledAlpha
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: TooltipPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: _CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF030
		Ram Offset 0x182700230
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026FF080
		Ram Offset 0x182700280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.BuildMenu_SubStructureEntry_Data
			Default Value: 
		Parameter 1:
			Name: selectedStructure
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
