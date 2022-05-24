Type: ProjectM.ConversionUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DestroyEntityAndChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D29560
		Ram Offset 0x182d2a760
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
		File Offset 0x02D2A0E0
		Ram Offset 0x182d2b2e0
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
		File Offset 0x02D29810
		Ram Offset 0x182d2aa10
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
		File Offset 0x02D29F00
		Ram Offset 0x182d2b100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: HasTransform:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D2A040
		Ram Offset 0x182d2b240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: StripEntityFromWorldsExcept:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2A2D0
		Ram Offset 0x182d2b4d0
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
		File Offset 0x026B9AE0
		Ram Offset 0x1826bace0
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
		File Offset 0x026B9720
		Ram Offset 0x1826ba920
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
		File Offset 0x02D29CC0
		Ram Offset 0x182d2aec0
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
		File Offset 0x02D2A240
		Ram Offset 0x182d2b440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 