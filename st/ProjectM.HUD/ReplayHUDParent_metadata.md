Type: ProjectM.UI.ReplayHUDParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Slider
		Type: UnityEngine.UI.Slider
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ScreenshotImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BottomBar
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Motions
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x40
		Has Default: False

	Field: StartRecordingButtonText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x48
		Has Default: False

	Field: PauseButtonText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x50
		Has Default: False

	Field: RecordCameraSweepButtonText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x58
		Has Default: False

	Field: PlaybackCameraSweepButtonText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x60
		Has Default: False

	Field: OnSliderPointerUp
		Type: System.Action
		Offset in Defining Type: 0x68
		Has Default: False

	Field: OnSliderPointerDown
		Type: System.Action
		Offset in Defining Type: 0x70
		Has Default: False

	Field: OnToggleRecordingClicked
		Type: System.Action
		Offset in Defining Type: 0x78
		Has Default: False

	Field: OnTogglePauseClicked
		Type: System.Action
		Offset in Defining Type: 0x80
		Has Default: False

	Field: OnToggleSweepRecordingClicked
		Type: System.Action
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnToggleSweepPlaybackClicked
		Type: System.Action
		Offset in Defining Type: 0x90
		Has Default: False

	Method: HandleSliderPointerDown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F162A0
		Ram Offset 0x180f16ea0
		Virtual Method Slot: 65535

	Method: HandleSliderPointerUp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F162C0
		Ram Offset 0x180f16ec0
		Virtual Method Slot: 65535

	Method: HandleToggleRecordingClicked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F16300
		Ram Offset 0x180f16f00
		Virtual Method Slot: 65535

	Method: HandleTogglePauseClicked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F162E0
		Ram Offset 0x180f16ee0
		Virtual Method Slot: 65535

	Method: HandleToggleSweepRecordingClicked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F16340
		Ram Offset 0x180f16f40
		Virtual Method Slot: 65535

	Method: HandleToggleSweepPlaybackClicked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F16320
		Ram Offset 0x180f16f20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
