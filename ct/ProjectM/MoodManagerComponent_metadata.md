Type: ProjectM.Presentation.MoodManagerComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Static Field: Instance
		Type: ProjectM.Presentation.MoodManagerComponent
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MainLight
		Type: UnityEngine.Light
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GlobalVolumeLayer1
		Type: UnityEngine.Rendering.Volume
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Default
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CastleIndoorMood
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FlyModeMood
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FlyModeMaxWeight
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035C8BF0
		Ram Offset 0x1835c9df0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035C8BB0
		Ram Offset 0x1835c9db0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035C8B80
		Ram Offset 0x1835c9d80
		Virtual Method Slot: 65535

	Method: SetMoodProfile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C8D10
		Ram Offset 0x1835c9f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeProfile
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C8D40
		Ram Offset 0x1835c9f40
		Virtual Method Slot: 65535
