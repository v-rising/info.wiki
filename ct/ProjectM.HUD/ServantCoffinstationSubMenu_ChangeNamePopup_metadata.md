Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup:
	Base Class: 
		ProjectM.UI.GenericPopup

	Interfaces:

	Field: NameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RandomizeButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MaleServantNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x50
		Has Default: False

	Field: FemaleServantNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x58
		Has Default: False

	Field: MountNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x60
		Has Default: False

	Field: NameStatus
		Type: LocalizedText
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RandomLocalizationKeys
		Type: RandomLocalizationKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnAwake:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B8D60
		Ram Offset 0x1830b9f60
		Virtual Method Slot: 5

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B90B0
		Ram Offset 0x1830ba2b0
		Virtual Method Slot: 65535

	Method: RandomizeServantName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B8FE0
		Ram Offset 0x1830ba1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderType
			Type: ProjectM.GenderType
			Default Value: 
	Method: GetRandomServantName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x030B8AE0
		Ram Offset 0x1830b9ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderType
			Type: ProjectM.GenderType
			Default Value: 
	Method: RandomizeMountName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B8E90
		Ram Offset 0x1830ba090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <OnAwake>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B9010
		Ram Offset 0x1830ba210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.String
			Default Value: 