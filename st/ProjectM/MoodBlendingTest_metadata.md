Type: ProjectM.Test.MoodBlendingTest:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Mood1
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Mood2
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BlendPercent
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DayNight
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AdditionalMood
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AdditionalMoodWeight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Mood1
		Type: ProjectM.Presentation.BlendedMood
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Mood2
		Type: ProjectM.Presentation.BlendedMood
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _AdditionalMoodBlend
		Type: ProjectM.Presentation.BlendedMood
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BlendStack
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEAD20
		Ram Offset 0x184ceb920
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEAC10
		Ram Offset 0x184ceb810
		Virtual Method Slot: 65535

	Method: OnBlendMoods:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEA220
		Ram Offset 0x184ceae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
