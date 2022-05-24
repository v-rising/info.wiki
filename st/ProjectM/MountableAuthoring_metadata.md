Type: ProjectM.MountableAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Static Field: MountInventoryInteractRadius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: MountBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxSpeedRange
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AccelerationRange
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RotationRange
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF43C0
		Ram Offset 0x184cf4fc0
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
		File Offset 0x04CF44E0
		Ram Offset 0x184cf50e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF4540
		Ram Offset 0x184cf5140
		Virtual Method Slot: 65535
