Type: ProjectM.UI.NewsPanelEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Static Field: IMAGE_CACHE_DIR
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ImageCache

	Field: ImageButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Image
		Type: UnityEngine.UI.RawImage
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TitleText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BodyText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LinkText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PrevButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: NextButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ReadMoreButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ProgressBar
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Border
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LK_OpenLinkInBrowser
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Data
		Type: ProjectM.UI.NewsPanelEntryData
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _DisplayProgress
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Progress
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: _OnProgressChange
		Type: System.Action`1<System.Boolean>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _OnPrev
		Type: System.Action
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _OnNext
		Type: System.Action
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _WebRequest
		Type: UnityEngine.Networking.UnityWebRequest
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Texture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _DownloadedImageUrlHash
		Type: System.String
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _Hover
		Type: System.Boolean
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: get_CacheDir:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01E0BF90
		Ram Offset 0x181e0d190
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0AB90
		Ram Offset 0x181e0bd90
		Virtual Method Slot: 65535

	Method: PrevButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B600
		Ram Offset 0x181e0c800
		Virtual Method Slot: 65535

	Method: NextButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B450
		Ram Offset 0x181e0c650
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B520
		Ram Offset 0x181e0c720
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B470
		Ram Offset 0x181e0c670
		Virtual Method Slot: 65535

	Method: ReadMoreButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B620
		Ram Offset 0x181e0c820
		Virtual Method Slot: 65535

	Method: IsValidLink:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E0B3F0
		Ram Offset 0x181e0c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: link
			Type: System.String
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0B6B0
		Ram Offset 0x181e0c8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.NewsPanelEntryData
			Default Value: 
		Parameter 1:
			Name: display
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: displayProgress
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: progress
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: onProgressChange
			Type: System.Action`1<System.Boolean>
			Default Value: 
		Parameter 5:
			Name: onPrev
			Type: System.Action
			Default Value: 
		Parameter 6:
			Name: onNext
			Type: System.Action
			Default Value: 
	Method: DoUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0AFD0
		Ram Offset 0x181e0c1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: display
			Type: System.Boolean
			Default Value: 
	Method: ShowTooltipIfHovered:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B750
		Ram Offset 0x181e0c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdateDownloader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0BBF0
		Ram Offset 0x181e0cdf0
		Virtual Method Slot: 65535

	Method: TrySaveTextureToDisk:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0BA60
		Ram Offset 0x181e0cc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 1:
			Name: imageUrlHash
			Type: System.String
			Default Value: 
	Method: TryLoadTextureFromDisk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E0B7F0
		Ram Offset 0x181e0c9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: imageUrlHash
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: tex
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: ClearWebRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0ADC0
		Ram Offset 0x181e0bfc0
		Virtual Method Slot: 65535

	Method: ComputeSha256Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01E0AE10
		Ram Offset 0x181e0c010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rawString
			Type: System.String
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0B540
		Ram Offset 0x181e0c740
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0B5A0
		Ram Offset 0x181e0c7a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0B510
		Ram Offset 0x181e0c710
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
