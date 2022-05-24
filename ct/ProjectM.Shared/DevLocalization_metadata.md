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
		File Offset 0x03B65140
		Ram Offset 0x183b66340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.LocalizationSettings
			Default Value: 
	Method: Load:
		Accessibility: Public
		Return Type: StunLocalization.DevLocalization
		File Offset 0x03B61FE0
		Ram Offset 0x183b631e0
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
		File Offset 0x03B61F30
		Ram Offset 0x183b63130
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
		File Offset 0x03B63770
		Ram Offset 0x183b64970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: _LoadJson:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B63060
		Ram Offset 0x183b64260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B62D20
		Ram Offset 0x183b63f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbacks
			Type: System.Boolean
			Default Value: True
	Method: _SaveXML:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B646B0
		Ram Offset 0x183b658b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: _SaveJson:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B63ED0
		Ram Offset 0x183b650d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
	Method: ReplaceOldColorCodes:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03B62BA0
		Ram Offset 0x183b63da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: GetFolders:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x03B60980
		Ram Offset 0x183b61b80
		Virtual Method Slot: 65535

	Method: GetLeafsSortedByGUID:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x03B60CB0
		Ram Offset 0x183b61eb0
		Virtual Method Slot: 65535

	Method: GetLeafsSortedByKey:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
		File Offset 0x03B60EE0
		Ram Offset 0x183b620e0
		Virtual Method Slot: 65535

	Method: Log:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B622F0
		Ram Offset 0x183b634f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.String
			Default Value: 
	Method: LogError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B62250
		Ram Offset 0x183b63450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: error
			Type: System.String
			Default Value: 
	Method: LogWarning:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B622A0
		Ram Offset 0x183b634a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warning
			Type: System.String
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x03B618E0
		Ram Offset 0x183b62ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x03B61C70
		Ram Offset 0x183b62e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTreeNode
		File Offset 0x03B617A0
		Ram Offset 0x183b629a0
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
		File Offset 0x03B61990
		Ram Offset 0x183b62b90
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
		File Offset 0x03B61F10
		Ram Offset 0x183b63110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyPath
			Type: System.String
			Default Value: 
	Method: HasGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B61DA0
		Ram Offset 0x183b62fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: HasGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B61CA0
		Ram Offset 0x183b62ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: ChangeKey:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B60310
		Ram Offset 0x183b61510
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
		File Offset 0x03B5F1A0
		Ram Offset 0x183b603a0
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
		File Offset 0x03B5F470
		Ram Offset 0x183b60670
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
		File Offset 0x03B62680
		Ram Offset 0x183b63880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: StunLocalization.LocalizationTreeNode
			Default Value: 
	Method: RemoveKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B62700
		Ram Offset 0x183b63900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: RemoveRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B62840
		Ram Offset 0x183b63a40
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
		File Offset 0x03B63050
		Ram Offset 0x183b64250
		Virtual Method Slot: 65535

	Method: SortNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B62E30
		Ram Offset 0x183b64030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: GetIncrementedName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03B60AA0
		Ram Offset 0x183b61ca0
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
		File Offset 0x03B60520
		Ram Offset 0x183b61720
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
		File Offset 0x03B625C0
		Ram Offset 0x183b637c0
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
		File Offset 0x03B612F0
		Ram Offset 0x183b624f0
		Virtual Method Slot: 65535

	Method: GetPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B61110
		Ram Offset 0x183b62310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidString
			Type: System.String
			Default Value: 
	Method: GetPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B61240
		Ram Offset 0x183b62440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: AddTag:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationTag
		File Offset 0x03B5FA50
		Ram Offset 0x183b60c50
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
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: ModifyTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B62340
		Ram Offset 0x183b63540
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
		File Offset 0x03B62990
		Ram Offset 0x183b63b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: CalculateAllReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B5FCB0
		Ram Offset 0x183b60eb0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B60970
		Ram Offset 0x183b61b70
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010306B0
		Ram Offset 0x1810318b0
		Virtual Method Slot: 4
