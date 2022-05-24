Type: ProjectM.UI.ReviveCancelAuthoring:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TextGiveUp
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TextDowned
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Progress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LKey_Downed
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_GiveUp
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: CancelTime
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Show
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F21600
		Ram Offset 0x180f22200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: age
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: lifetime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: attack1
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 3:
			Name: showAbortText
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F21790
		Ram Offset 0x180f22390
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
