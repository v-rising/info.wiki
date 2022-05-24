Type: ProjectM.UI.UseCharacterHudProgressBarAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ShowOn
		Type: ProjectM.UI.HudShowOn
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ShowFilter
		Type: ProjectM.UI.HudShowFilter
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Importance
		Type: ProjectM.UI.Importance
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Reverse
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD5670
		Ram Offset 0x180fd6270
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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD5840
		Ram Offset 0x180fd6440
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD58C0
		Ram Offset 0x180fd64c0
		Virtual Method Slot: 65535
