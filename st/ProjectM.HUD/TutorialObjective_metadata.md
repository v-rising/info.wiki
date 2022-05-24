Type: ProjectM.UI.TutorialObjective:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: KeyMapping
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizationKey>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Text
		Type: System.Collections.Generic.List`1<LocalizedText>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: KeybindImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Button
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AutoCompleteTime
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MinimumActiveTime
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ActivationDelayTime
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ForceUIUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Method: get_Type:
		Accessibility: Public
		Return Type: StunShared.UI.TutorialObjectiveType
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: UpdateUINextFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
