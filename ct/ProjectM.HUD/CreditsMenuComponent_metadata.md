Type: CreditsMenuComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		CreditsMenuComponent/CreditsEntry
		CreditsMenuComponent/TextCreditsEntry
		CreditsMenuComponent/SpacingEntry
		CreditsMenuComponent/ImageCreditsEntry

	Field: EntriesParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Entries
		Type: System.Collections.Generic.List`1<UnityEngine.RectTransform>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: StunlockLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x30
		Has Default: False

	Field: VRisingLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UnityLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FMODLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VivoxLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x50
		Has Default: False

	Field: HuwizLogo
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SpacingPrefab
		Type: CreditsSpacingEntry
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ImagePrefab
		Type: CreditsImageEntry
		Offset in Defining Type: 0x68
		Has Default: False

	Field: TextPrefab
		Type: CreditsTextEntry
		Offset in Defining Type: 0x70
		Has Default: False

	Field: StunlockList
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x78
		Has Default: False

	Field: StunlockAdditionalList
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x80
		Has Default: False

	Field: VoiceActors
		Type: System.Collections.Generic.List`1<VOCredits>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _UpcomingEntries
		Type: System.Collections.Generic.List`1<CreditsMenuComponent/CreditsEntry>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D91390
		Ram Offset 0x182d92590
		Virtual Method Slot: 65535

	Method: AddLogo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90C30
		Ram Offset 0x182d91e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: Image
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 1:
			Name: preSpacing
			Type: System.Single
			Default Value: 0
		Parameter 2:
			Name: postSpacing
			Type: System.Single
			Default Value: 100
		Parameter 3:
			Name: scale
			Type: System.Single
			Default Value: 1
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D925C0
		Ram Offset 0x182d937c0
		Virtual Method Slot: 65535

	Method: AddStandardName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90DA0
		Ram Offset 0x182d91fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: personName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 36
	Method: AddCategory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90B70
		Ram Offset 0x182d91d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: personName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 42
	Method: AddSubCategory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90E60
		Ram Offset 0x182d92060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: personName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 24
	Method: AddSpacing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90D00
		Ram Offset 0x182d91f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spacing
			Type: System.Single
			Default Value: 
	Method: InstantiateNextEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D90F20
		Ram Offset 0x182d92120
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D92A40
		Ram Offset 0x182d93c40
		Virtual Method Slot: 65535
