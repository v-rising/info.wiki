Type: GameDataConversionUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetSafeAdditionalEntityCreationTarget:
		Accessibility: Public
		Return Type: UnityEngine.Component
		File Offset 0x0455F9D0
		Ram Offset 0x1845605d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: RegisterPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455FA90
		Ram Offset 0x184560690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: assetGuid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 3:
			Name: prefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: isSpawnable
			Type: System.Boolean
			Default Value: False
		Parameter 6:
			Name: memberName
			Type: System.String
			Default Value: 
		Parameter 7:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 8:
			Name: lineNumber
			Type: System.Int32
			Default Value: 0
	Method: RegisterDataEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A4A910
		Ram Offset 0x181a4b510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 
	Method: RegisterManagedPrefabData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A4B310
		Ram Offset 0x181a4bf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: component
			Type: T
			Default Value: 