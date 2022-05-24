Type: StunLocalization.LocalizationTreeNode:
	Base Class: 
		System.Object

	Interfaces:

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _References
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ChildNodes
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Tags
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IsModified
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <Parent>k__BackingField
		Type: StunLocalization.LocalizationTreeNode
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LocalizationData
		Type: StunLocalization.DeveloperLocalizationData
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <IsFolder>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False

	Method: get_References:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DAEEB0
		Ram Offset 0x180dafab0
		Virtual Method Slot: 65535

	Method: set_References:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAEFF0
		Ram Offset 0x180dafbf0
		Virtual Method Slot: 65535

	Method: set_Text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAF440
		Ram Offset 0x180db0040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAECE0
		Ram Offset 0x180daf8e0
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAF370
		Ram Offset 0x180daff70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_GUID:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAEDC0
		Ram Offset 0x180daf9c0
		Virtual Method Slot: 65535

	Method: get_ForceEnglish:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DAEDA0
		Ram Offset 0x180daf9a0
		Virtual Method Slot: 65535

	Method: get_CombinedTags:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAEAE0
		Ram Offset 0x180daf6e0
		Virtual Method Slot: 65535

	Method: get_Path:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DAEE20
		Ram Offset 0x180dafa20
		Virtual Method Slot: 65535

	Method: get_ChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_Parent:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: get_TotalFolderChildren:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DAF0B0
		Ram Offset 0x180dafcb0
		Virtual Method Slot: 65535

	Method: get_TotalNonFolderChildren:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DAF200
		Ram Offset 0x180dafe00
		Virtual Method Slot: 65535

	Method: get_IsFolder:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DAEE10
		Ram Offset 0x180dafa10
		Virtual Method Slot: 65535

	Method: set_IsFolder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAF430
		Ram Offset 0x180db0030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAEA00
		Ram Offset 0x180daf600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: SetLocalizationData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE9C0
		Ram Offset 0x180daf5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationData
			Type: StunLocalization.DeveloperLocalizationData
			Default Value: 
	Method: RefreshLocalizationKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE240
		Ram Offset 0x180daee40
		Virtual Method Slot: 65535

	Method: AddChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAD270
		Ram Offset 0x180dade70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: child
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: SetChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE680
		Ram Offset 0x180daf280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: children
			Type: System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: GetAllChildren:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x00DAD580
		Ram Offset 0x180dae180
		Virtual Method Slot: 65535

	Method: GetAllLeafs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x00DAD910
		Ram Offset 0x180dae510
		Virtual Method Slot: 65535

	Method: GetAllFolders:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x00DAD750
		Ram Offset 0x180dae350
		Virtual Method Slot: 65535

	Method: GetAllChildKeys:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x00DAD360
		Ram Offset 0x180dadf60
		Virtual Method Slot: 65535

	Method: GetLocalTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: SetIsModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE7E0
		Ram Offset 0x180daf3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: True
	Method: RemoveChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE390
		Ram Offset 0x180daef90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: childName
			Type: System.String
			Default Value: 
	Method: AddTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAD2E0
		Ram Offset 0x180dadee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: RemoveTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE520
		Ram Offset 0x180daf120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: IsOfTag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DADCE0
		Ram Offset 0x180dae8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeParents
			Type: System.Boolean
			Default Value: True
	Method: IsOfTags:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DADFD0
		Ram Offset 0x180daebd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.String[]
			Default Value: 
		Parameter 1:
			Name: includeParents
			Type: System.Boolean
			Default Value: True
	Method: IsOfTagsAny:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DADF00
		Ram Offset 0x180daeb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tags
			Type: System.String[]
			Default Value: 
		Parameter 1:
			Name: includeParents
			Type: System.Boolean
			Default Value: True
	Method: GetAllTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x00DADB20
		Ram Offset 0x180dae720
		Virtual Method Slot: 65535

	Method: ModifyTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAE0A0
		Ram Offset 0x180daeca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newName
			Type: System.String
			Default Value: 