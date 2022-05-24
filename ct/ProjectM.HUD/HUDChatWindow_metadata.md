Type: ProjectM.UI.HUDChatWindow:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ContentCanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TextNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ChatMessagePrefab
		Type: ProjectM.UI.ChatMessageLine
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ChatInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ScrollViewGraphic
		Type: UnityEngine.UI.Graphic
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ScrollViewportGraphic
		Type: UnityEngine.UI.Graphic
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PlaceholderText
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: GlobalModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: AlliesModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: WhisperModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LocalModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: SystemModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: GlobalKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: AlliesKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: WhisperKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LocalKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: SystemKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: NoSuchCommandExists
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: NoVampireWithThatNameFound
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: YouAreNotInAClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ToWhisperKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: KillCommandWarning
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: ScrollView
		Type: UnityEngine.UI.ScrollRect
		Offset in Defining Type: 0x140
		Has Default: False

	Field: Colors
		Type: ProjectM.UI.ChatColorsAsset
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _ChatLines
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine>
		Offset in Defining Type: 0x150
		Has Default: False

	Method: get_ChatLines:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine>
		File Offset 0x02B8EE60
		Ram Offset 0x182b90060
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8EA80
		Ram Offset 0x182b8fc80
		Virtual Method Slot: 65535

	Method: ClearInputText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8E9F0
		Ram Offset 0x182b8fbf0
		Virtual Method Slot: 65535

	Method: FocusInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8EA40
		Ram Offset 0x182b8fc40
		Virtual Method Slot: 65535

	Method: SetPlaceholderMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8EC70
		Ram Offset 0x182b8fe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.Network.ChatMessageType
			Default Value: 
		Parameter 1:
			Name: whisperUserName
			Type: System.String
			Default Value: 
	Method: MessageTypeString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02B8EB30
		Ram Offset 0x182b8fd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
