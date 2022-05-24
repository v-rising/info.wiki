Type: ProjectM.ShowOnBuffBarAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: UseParentNameAndDescription
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DescriptionBuilder
		Type: ProjectM.UI.LocalizedStringBuilder
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: IsDebuff
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DisplayLifetime
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3F5F0
		Ram Offset 0x180c401f0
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
		File Offset 0x00C3F7A0
		Ram Offset 0x180c403a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3F820
		Ram Offset 0x180c40420
		Virtual Method Slot: 65535
