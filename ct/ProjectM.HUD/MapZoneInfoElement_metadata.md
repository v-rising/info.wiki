Type: ProjectM.UI.MapZoneInfoElement:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ContentRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NameText
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DescriptionText
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LK_Entering
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LK_Discovered
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CAF2C0
		Ram Offset 0x181cb04c0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
