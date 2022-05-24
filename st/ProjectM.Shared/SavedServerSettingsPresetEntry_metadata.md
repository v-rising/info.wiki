Type: ProjectM.UI.SavedServerSettingsPresetEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NameText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TimestampText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DeleteButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OfficialButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BackgroundNormal
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BackgroundSelected
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ColorNormal
		Type: UnityEngine.Color
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ColorHover
		Type: UnityEngine.Color
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ClickSoundType
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x90
		Has Default: False

	Field: HoverSoundType
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x94
		Has Default: False

	Field: OnSelected
		Type: System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: OnDeleteClicked
		Type: System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _Hovered
		Type: System.Boolean
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _Selected
		Type: System.Boolean
		Offset in Defining Type: 0xA9
		Has Default: False

	Field: _FullFilePath
		Type: System.String
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _Name
		Type: System.String
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Description
		Type: System.String
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Settings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _Hash
		Type: System.String
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _Type
		Type: ProjectM.UI.ServerSettingsPresetType
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: get_Settings:
		Accessibility: Public
		Return Type: ProjectM.ServerGameSettings
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: get_Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00824EE0
		Ram Offset 0x180825ae0
		Virtual Method Slot: 65535

	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 65535

	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: get_FullFilePath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01531350
		Ram Offset 0x181531f50
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015313D0
		Ram Offset 0x181531fd0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01531420
		Ram Offset 0x181532020
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01531550
		Ram Offset 0x181532150
		Virtual Method Slot: 65535

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01531080
		Ram Offset 0x181531c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullFilePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: template
			Type: ProjectM.ServerGameSettingsTemplate
			Default Value: 
		Parameter 2:
			Name: presetType
			Type: ProjectM.UI.ServerSettingsPresetType
			Default Value: 
	Method: OnClick_DeleteButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01531300
		Ram Offset 0x181531f00
		Virtual Method Slot: 65535

	Method: TryDeletePreset:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01531430
		Ram Offset 0x181532030
		Virtual Method Slot: 65535

	Method: Deselect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01531070
		Ram Offset 0x181531c70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
