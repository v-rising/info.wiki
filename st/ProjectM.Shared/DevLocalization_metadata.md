Type: StunLocalization.DevLocalization:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		StunLocalization.DevLocalization/JsonStructure
		StunLocalization.DevLocalization/<>c
		StunLocalization.DevLocalization/<>c__DisplayClass32_0
		StunLocalization.DevLocalization/<>c__DisplayClass44_0

	Static Field: CURRENT_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: LocalizationTree
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: GuidToPath
		Type: System.Collections.Generic.Dictionary`2<System.Guid,System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OnLocalizationFileWatchLoaded
		Type: System.Action
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnSave
		Type: System.Action
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Tags
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTag>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Settings
		Type: StunLocalization.LocalizationSettings
		Offset in Defining Type: 0x38
		Has Default: False

	Field: disposedValue
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02000FB0
		Ram Offset 0x182001bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.LocalizationSettings
			Default Value: 
	Method: Load:
		Accessibility: Public
		Return Type: StunLocalization.DevLocalization
		File Offset 0x01FFDE50
		Ram Offset 0x181ffea50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.LocalizationSettings
			Default Value: 
		Parameter 1:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: enableFileWatcher
			Type: System.Boolean
			Default Value: True
	Method: LoadLocalization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFDDA0
		Ram Offset 0x181ffe9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: removePreviousEntries
			Type: System.Boolean
			Default Value: False
	Method: _LoadXML:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFF5E0
		Ram Offset 0x1820001e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: _LoadJson:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFEED0
		Ram Offset 0x181fffad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFEB90
		Ram Offset 0x181fff790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbacks
			Type: System.Boolean
			Default Value: True
	Method: _SaveXML:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02000520
		Ram Offset 0x182001120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: _SaveJson:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFFD40
		Ram Offset 0x182000940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: ReplaceOldColorCodes:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01FFEA10
		Ram Offset 0x181fff610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: GetFolders:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x01FFC7F0
		Ram Offset 0x181ffd3f0
		Virtual Method Slot: 65535

	Method: GetLeafsSortedByGUID:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x01FFCB20
		Ram Offset 0x181ffd720
		Virtual Method Slot: 65535

	Method: GetLeafsSortedByKey:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x01FFCD50
		Ram Offset 0x181ffd950
		Virtual Method Slot: 65535

	Method: Log:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFE160
		Ram Offset 0x181ffed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.String
			Default Value: 
	Method: LogError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFE0C0
		Ram Offset 0x181ffecc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: error
			Type: System.String
			Default Value: 
	Method: LogWarning:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFE110
		Ram Offset 0x181ffed10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warning
			Type: System.String
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFD750
		Ram Offset 0x181ffe350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFDAE0
		Ram Offset 0x181ffe6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFD610
		Ram Offset 0x181ffe210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: exists
			Type: System.Boolean
			Default Value: 
	Method: Get:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFD800
		Ram Offset 0x181ffe400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: exists
			Type: System.Boolean
			Default Value: 
	Method: HasKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FFDD80
		Ram Offset 0x181ffe980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyPath
			Type: System.String
			Default Value: 
	Method: HasGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FFDC10
		Ram Offset 0x181ffe810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: HasGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FFDB10
		Ram Offset 0x181ffe710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: ChangeKey:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FFC160
		Ram Offset 0x181ffcd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
		Parameter 1:
			Name: key
			Type: System.String
			Default Value: 
	Method: AddKey:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFAFF0
		Ram Offset 0x181ffbbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: timeModified
			Type: System.Nullable`1<System.DateTime>
			Default Value: 
		Parameter 2:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 3:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: forceEnglish
			Type: System.Boolean
			Default Value: False
		Parameter 6:
			Name: transliterate
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: tags
			Type: System.String[]
			Default Value: 
		Parameter 8:
			Name: state
			Type: StunLocalization.TranslationState
			Default Value: 0
	Method: AddNode:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x01FFB2C0
		Ram Offset 0x181ffbec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: tags
			Type: System.String[]
			Default Value: 
		Parameter 2:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: RemoveKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFE4F0
		Ram Offset 0x181fff0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: RemoveKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFE570
		Ram Offset 0x181fff170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: RemoveRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFE6B0
		Ram Offset 0x181fff2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: node
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: SortTree:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFEEC0
		Ram Offset 0x181fffac0
		Virtual Method Slot: 65535

	Method: SortNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FFECA0
		Ram Offset 0x181fff8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: GetIncrementedName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01FFC910
		Ram Offset 0x181ffd510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: CopyNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFC370
		Ram Offset 0x181ffcf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dragNode
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
		Parameter 1:
			Name: targetNode
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: MoveNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFE430
		Ram Offset 0x181fff030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dragNode
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
		Parameter 1:
			Name: targetNode
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: GetSourceFiles:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x01FFD160
		Ram Offset 0x181ffdd60
		Virtual Method Slot: 65535

	Method: GetPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FFCF80
		Ram Offset 0x181ffdb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: GetPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FFD0B0
		Ram Offset 0x181ffdcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: AddTag:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTag
		File Offset 0x01FFB8A0
		Ram Offset 0x181ffc4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
	Method: GetTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTag>
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: ModifyTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFE1B0
		Ram Offset 0x181ffedb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: newDescription
			Type: System.String
			Default Value: 
	Method: RemoveTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFE800
		Ram Offset 0x181fff400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: CalculateAllReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFBB00
		Ram Offset 0x181ffc700
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FFC7C0
		Ram Offset 0x181ffd3c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FFC7D0
		Ram Offset 0x181ffd3d0
		Virtual Method Slot: 4
