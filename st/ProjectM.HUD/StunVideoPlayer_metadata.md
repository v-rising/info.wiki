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
		File Offset 0x00FC2940
		Ram Offset 0x180fc3540
		Virtual Method Slot: 65535

	Method: SetAsset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC25A0
		Ram Offset 0x180fc31a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: videoAsset
			Type: ProjectM.UI.StunVideoAsset
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC2580
		Ram Offset 0x180fc3180
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC2610
		Ram Offset 0x180fc3210
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC25F0
		Ram Offset 0x180fc31f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
