Type: ProjectM.BonfireAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: InputItem
		Type: ProjectM.WeakAssetReference`1<ProjectM.ItemDataComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BurnTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TimeToGetToFullStrength
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TimeToGetToZeroStrength
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: StartScale
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EndScale
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF7930
		Ram Offset 0x181df8b30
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
		File Offset 0x01DF7A70
		Ram Offset 0x181df8c70
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF7AF0
		Ram Offset 0x181df8cf0
		Virtual Method Slot: 65535
