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
		File Offset 0x025888E0
		Ram Offset 0x182589ae0
		Virtual Method Slot: 65535

	Method: set_References:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02588A20
		Ram Offset 0x182589c20
		Virtual Method Slot: 65535

	Method: set_Text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588E60
		Ram Offset 0x18258a060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02588720
		Ram Offset 0x182589920
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588DA0
		Ram Offset 0x182589fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_GUID:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02588800
		Ram Offset 0x182589a00
		Virtual Method Slot: 65535

	Method: get_ForceEnglish:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025887E0
		Ram Offset 0x1825899e0
		Virtual Method Slot: 65535

	Method: get_CombinedTags:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02588520
		Ram Offset 0x182589720
		Virtual Method Slot: 65535

	Method: get_Path:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02588850
		Ram Offset 0x182589a50
		Virtual Method Slot: 65535

	Method: get_ChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_Parent:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: get_TotalFolderChildren:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02588AE0
		Ram Offset 0x182589ce0
		Virtual Method Slot: 65535

	Method: get_TotalNonFolderChildren:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02588C30
		Ram Offset 0x182589e30
		Virtual Method Slot: 65535

	Method: get_IsFolder:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E24930
		Ram Offset 0x180e25b30
		Virtual Method Slot: 65535

	Method: set_IsFolder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E24A10
		Ram Offset 0x180e25c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588440
		Ram Offset 0x182589640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: SetLocalizationData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588400
		Ram Offset 0x182589600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationData
			Type: StunLocalization.DeveloperLocalizationData
			Default Value: 
	Method: RefreshLocalizationKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02587C80
		Ram Offset 0x182588e80
		Virtual Method Slot: 65535

	Method: AddChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02586CB0
		Ram Offset 0x182587eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: child
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: SetChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025880C0
		Ram Offset 0x1825892c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: children
			Type: System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: GetAllChildren:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x02586FC0
		Ram Offset 0x1825881c0
		Virtual Method Slot: 65535

	Method: GetAllLeafs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x02587350
		Ram Offset 0x182588550
		Virtual Method Slot: 65535

	Method: GetAllFolders:
		Accessibility: Assembly
		Return Type: System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x02587190
		Ram Offset 0x182588390
		Virtual Method Slot: 65535

	Method: GetAllChildKeys:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x02586DA0
		Ram Offset 0x182587fa0
		Virtual Method Slot: 65535

	Method: GetLocalTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: SetIsModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02588220
		Ram Offset 0x182589420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: True
	Method: RemoveChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02587DD0
		Ram Offset 0x182588fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: childName
			Type: System.String
			Default Value: 
	Method: AddTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02586D20
		Ram Offset 0x182587f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: RemoveTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02587F60
		Ram Offset 0x182589160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: IsOfTag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02587720
		Ram Offset 0x182588920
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
		File Offset 0x02587A10
		Ram Offset 0x182588c10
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
		File Offset 0x02587940
		Ram Offset 0x182588b40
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
		File Offset 0x02587560
		Ram Offset 0x182588760
		Virtual Method Slot: 65535

	Method: ModifyTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02587AE0
		Ram Offset 0x182588ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newName
			Type: System.String
			Default Value: 