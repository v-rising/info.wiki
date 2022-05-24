Type: ServantCoffinstationSubMenu_ProgressBar:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Image
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LKey_InProgress
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LKey_Finished
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0169BC00
		Ram Offset 0x18169c800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentProgress
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: finishedProgress
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: isFinished
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: multiplier
			Type: System.Single
			Default Value: 1
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
