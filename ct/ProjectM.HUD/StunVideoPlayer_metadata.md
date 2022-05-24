Type: ProjectM.UI.StunVideoPlayer:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Player
		Type: UnityEngine.Video.VideoPlayer
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SubtitleHolder
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Subtitle
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: VideoAsset
		Type: ProjectM.UI.StunVideoAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CurrentSubtitleEntry
		Type: System.Nullable`1<ProjectM.UI.SubtitleEntry>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_isPlaying:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BF0F0
		Ram Offset 0x1827c02f0
		Virtual Method Slot: 65535

	Method: SetAsset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BED50
		Ram Offset 0x1827bff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: videoAsset
			Type: ProjectM.UI.StunVideoAsset
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BED30
		Ram Offset 0x1827bff30
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BEDC0
		Ram Offset 0x1827bffc0
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BEDA0
		Ram Offset 0x1827bffa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
