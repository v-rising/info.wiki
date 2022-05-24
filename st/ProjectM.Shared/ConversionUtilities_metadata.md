Type: ProjectM.ConversionUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DestroyEntityAndChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C88E0
		Ram Offset 0x1813c94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: gameObjectLookup
			Type: ProjectM.GameObjectLookupConversionSystem
			Default Value: 
		Parameter 2:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: RemoveAllComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9460
		Ram Offset 0x1813ca060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroySelfAndChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C8B90
		Ram Offset 0x1813c9790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: gameObjectLookup
			Type: ProjectM.GameObjectLookupConversionSystem
			Default Value: 
		Parameter 2:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetSynced:
		Accessibility: Public
		Return Type: ProjectM.SyncedCollection
		File Offset 0x013C9280
		Ram Offset 0x1813c9e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: HasTransform:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C93C0
		Ram Offset 0x1813c9fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: StripEntityFromWorldsExcept:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C9650
		Ram Offset 0x1813ca250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: worlds
			Type: ProjectM.WorldType[]
			Default Value: 
	Method: StripComponentFromWorldsExcept:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F45770
		Ram Offset 0x180f46370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: worlds
			Type: ProjectM.WorldType[]
			Default Value: 
	Method: StripBufferFromWorldsExcept:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: worlds
			Type: ProjectM.WorldType[]
			Default Value: 
	Method: PrivateStripComponentFromWorldsExcept:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F453B0
		Ram Offset 0x180f45fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: worlds
			Type: ProjectM.WorldType[]
			Default Value: 
	Method: GetConversionWorldEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013C9040
		Ram Offset 0x1813c9c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: RemoveECSTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C95C0
		Ram Offset 0x1813ca1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 