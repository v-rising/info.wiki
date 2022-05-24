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
		File Offset 0x0169B790
		Ram Offset 0x18169c390
		Virtual Method Slot: 5

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0169BAE0
		Ram Offset 0x18169c6e0
		Virtual Method Slot: 65535

	Method: RandomizeServantName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0169BA10
		Ram Offset 0x18169c610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderType
			Type: ProjectM.GenderType
			Default Value: 
	Method: GetRandomServantName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0169B510
		Ram Offset 0x18169c110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: genderType
			Type: ProjectM.GenderType
			Default Value: 
	Method: RandomizeMountName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0169B8C0
		Ram Offset 0x18169c4c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <OnAwake>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0169BA40
		Ram Offset 0x18169c640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.String
			Default Value: 