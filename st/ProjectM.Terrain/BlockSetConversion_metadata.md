Type: ProjectM.Terrain.BlockSetConversion:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		Unity.Entities.IDeclareReferencedPrefabs

	Field: RawBlockset
		Type: ProjectM.Terrain.BlockSetData
		Offset in Defining Type: 0x18
		Has Default: False

	Method: DeclareReferencedPrefabs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01804200
		Ram Offset 0x181804e00
		Virtual Method Slot: 5

		Parameter 0:
			Name: referencedPrefabs
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018038A0
		Ram Offset 0x1818044a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blockSetEntity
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
	Method: SetNameRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01804340
		Ram Offset 0x181804f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: current
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 3:
			Name: rootName
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: counter
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: makePrefab
			Type: System.Boolean
			Default Value: 
	Method: CreateTileSetData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01803BF0
		Ram Offset 0x1818047f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockSetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: tileSet
			Type: ProjectM.Terrain.FullBlocksetDefinition
			Default Value: 
		Parameter 2:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: AddEditorData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainPrefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: tileSet
			Type: ProjectM.Terrain.FullBlocksetDefinition
			Default Value: 
	Method: AddPrefabComponnets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01803780
		Ram Offset 0x181804380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: UnityEngine.GameObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
