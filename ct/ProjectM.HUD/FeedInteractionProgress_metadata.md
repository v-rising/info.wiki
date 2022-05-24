Type: ProjectM.UI.FeedInteractionProgress:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TextFeed
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TextAbort
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Progress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BloodType_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_Revive
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LKey_ShareKnowledge
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LKey_Feed
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LKey_FeedVBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Show
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B87D30
		Ram Offset 0x182b88f30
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
			Name: isRevive
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: isShareKnowledge
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: bloodConsume
			Type: System.Nullable`1<ProjectM.BloodConsumeSource>
			Default Value: 
		Parameter 7:
			Name: blood
			Type: System.Nullable`1<ProjectM.Blood>
			Default Value: 
		Parameter 8:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B88420
		Ram Offset 0x182b89620
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
