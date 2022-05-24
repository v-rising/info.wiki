Type: ProjectM.UI.SpawnMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Root
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Motion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SpawnText
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LKey_PressButtonToSpawnKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0x98
		Has Default: False

	Field: MenuExitDelay
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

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
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
