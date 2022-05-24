Type: NewSaveListEntryComponent:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Nested Types:
		NewSaveListEntryComponent/<>c__DisplayClass5_0

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NameText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: GameModeText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LastSaved
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Data
		Type: SaveListEntryData
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082C940
		Ram Offset 0x18082d540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onClick
			Type: System.Action
			Default Value: 
		Parameter 1:
			Name: onDoubleClick
			Type: System.Action
			Default Value: 
	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082CA90
		Ram Offset 0x18082d690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uiData
			Type: SaveListEntryData
			Default Value: 
		Parameter 1:
			Name: isSelected
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
